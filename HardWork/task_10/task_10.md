Для себя "красным флагом" в части противоречия принципу SPR принял
крупное совмещение функционала при присваивании к одной переменной,
которая, вдобавко, "сдобрена" сложной фильтрацией многоступенчатой.
Данных проблем изрядно встречается в моем дипломном проекте

Пример 1.

```python
qs = VehicleTrackPoint.objects.select_related(
            "vehicle__enterprise"
        ).filter(
            vehicle__enterprise__in=manager.enterprises.all(),
            vehicle_id=vehicle_id,
        )
```

Данная строка является целой цепочкой ORM-вызовов, по сути God-method
Здесь смешивается парсинг, бизнес-логика, доступ к наддым в БД.
Логичнее всего разбить процесс формирования queryset на несколько
методов внутри данного класса.

```python
def _get_enterprises(self, manager):
    return manager.enterprises.all()


def _get_track_points(self, manager, vehicle_id):
    qs = VehicleTrackPoint.objects.select_related(
        "vehicle__enterprise",
    )

    qs = qs.filter(
        vehicle__enterprise__in=self._get_enterprises(manager),
        vehicle_id=vehicle_id,
    )

    return qs.order_by("timestamp")
```

Пример 2.

В `VehicleTripPointsRangeAPIView.get_queryset` ключ кэша собирается одной длинной f-строкой. В ней сразу берутся параметры запроса, идентификатор машины и пользователя.

Было:

```python
cache_key = f"trip_points_range:{self.kwargs.get('pk')}:{self.request.query_params.get('start')}:{self.request.query_params.get('end')}:{self.request.user.id}"
```

Стало:

```python
params = self.request.query_params
vehicle_id = self.kwargs.get("pk")
start = params.get("start")
end = params.get("end")
user_id = self.request.user.id

cache_key = (
    f"trip_points_range:{vehicle_id}:"
    f"{start}:{end}:{user_id}"
)
```

Длинная строка разбита на понятные части. По ним сразу видно, из каких значений состоит ключ.

Пример 3.

В том же методе `annotate` содержит вложенный подзапрос, поэтому формирование queryset выглядит как одна большая цепочка.

Было:

```python
qs = (
    VehicleTrackPoint.objects.filter(vehicle_id=vehicle_id)
    .annotate(
        trip_id=Subquery(
            trips.filter(
                start_timestamp__lte=OuterRef("timestamp"),
                end_timestamp__gte=OuterRef("timestamp"),
            ).values("id")[:1]
        )
    )
    .filter(trip_id__isnull=False)
)
```

Стало:

```python
trip_id_subquery = trips.filter(
    start_timestamp__lte=OuterRef("timestamp"),
    end_timestamp__gte=OuterRef("timestamp"),
).values("id")[:1]

qs = VehicleTrackPoint.objects.filter(vehicle_id=vehicle_id)
qs = qs.annotate(trip_id=Subquery(trip_id_subquery))
qs = qs.filter(trip_id__isnull=False)
```

Здесь не создаются отдельные методы для каждого действия. Просто видно три последовательных шага: исходные точки, поиск поездки для точки и отбор точек, у которых поездка нашлась.

Пример 4.

В `VehicleTripsAPIView.get_queryset` начальный и конечный подзапросы отличаются только сортировкой, но фильтр точек целиком повторяется.

Было:

```python
start_point_subquery = (
    VehicleTrackPoint.objects.filter(
        vehicle=OuterRef("vehicle"),
        timestamp__gte=OuterRef("start_timestamp"),
        timestamp__lte=OuterRef("end_timestamp"),
    )
    .order_by("timestamp")
    .values("id")[:1]
)

end_point_subquery = (
    VehicleTrackPoint.objects.filter(
        vehicle=OuterRef("vehicle"),
        timestamp__gte=OuterRef("start_timestamp"),
        timestamp__lte=OuterRef("end_timestamp"),
    )
    .order_by("-timestamp")
    .values("id")[:1]
)
```

Стало:

```python
def _get_trip_point_subquery(self, ordering):
    return VehicleTrackPoint.objects.filter(
        vehicle=OuterRef("vehicle"),
        timestamp__gte=OuterRef("start_timestamp"),
        timestamp__lte=OuterRef("end_timestamp"),
    ).order_by(ordering).values("id")[:1]


start_point_subquery = self._get_trip_point_subquery("timestamp")
end_point_subquery = self._get_trip_point_subquery("-timestamp")
```

Общий фильтр теперь написан один раз. В месте вызова задается только нужное направление сортировки.

Пример 5.

В расчете общего пробега дата начала и конца формируется одной строкой. В ней повторяются проверки `exists()` и обращения к queryset.

Было:

```python
"duration": f"{vehicle_points.first().timestamp.date() if vehicle_points.exists() else ''} - {vehicle_points.last().timestamp.date() if vehicle_points.exists() else ''}",
```

Стало:

```python
first_point = vehicle_points.first()
last_point = vehicle_points.last()

start_date = first_point.timestamp.date() if first_point else ""
end_date = last_point.timestamp.date() if last_point else ""
duration = f"{start_date} - {end_date}"

results.append(
    {
        "vehicle": vehicle.plate_number,
        "duration": duration,
        "value": round(dist, 2),
        "report_type": "Общий пробег",
    }
)
```

Получение крайних точек и сборка строки теперь читаются отдельно. Проверка `exists()` больше не выполняется дважды перед получением этих же точек.
