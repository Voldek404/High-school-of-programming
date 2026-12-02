# Плохой стиль в TaxiTracker

В очередной раз под лупой рассмотрел многострадальный дипломный проект

## 1.1. Методы, которые нужны только тестам

Под первый пункт с натяжкой подходит метод, который толком ничего не проверяет, только лишь печатает CSRF токен, избыточный, будто в нагрузку.

Было:

```python
class VehiclesCSRFTest(TestCase):
    def setUp(self):
        self.client = Client(enforce_csrf_checks=True)

        User = get_user_model()
        self.user = User.objects.create_user(
            username='manager_3',
            password='12345678asd',
            is_staff=True
        )

        self.client.login(username='manager_3', password='12345678asd')

        self.brand = Brand.objects.create(
            product_name='TestBrand',
            fuel_tank_capacity=50,
            country_of_origin='TestCountry',
            car_class='A',
            maximum_load_kg=1000,
            number_of_passengers=4
        )

        request = HttpRequest()
        self.csrf_token = get_token(request)
        self.client.cookies['csrftoken'] = self.csrf_token

    def test_get_csrf_token_directly(self):
        request = HttpRequest()
        request.method = 'GET'
        print(get_token(request))

    def test_csrf_protection_works(self):
        response = self.client.post(
            '/api/v1/vehicles/',
            data=json.dumps({
                "plate_number": "X999XX178",
                "prod_date": "2025-01-01",
                "odometer": 0,
                "price": 1000000,
                "color": "Синий",
                "brand": self.brand.id
            }),
            content_type='application/json'
        )
        self.assertEqual(response.status_code, HTTPStatus.FORBIDDEN)

    def test_csrf_with_wrong_token(self):
        response = self.client.post(
            '/api/v1/vehicles/',
            data=json.dumps({
                "plate_number": "Z999ZZ178",
                "prod_date": "2025-01-01",
                "odometer": 0,
                "price": 1000000,
                "color": "Зеленый",
                "brand": self.brand.id
            }),
            content_type='application/json',
            HTTP_X_CSRFTOKEN='WRONG_TOKEN_123'
        )
        self.assertEqual(response.status_code, HTTPStatus.FORBIDDEN)

    def test_get_request_works(self):
        response = self.client.get('/api/v1/vehicles/')
        self.assertEqual(response.status_code, HTTPStatus.OK)
```

Стало: удаляем только тест, который проверяет работу Django вместо приложения. Остальные проверки остаются:

```python
class VehiclesCSRFTest(TestCase):
    def setUp(self):
        self.client = Client(enforce_csrf_checks=True)

        User = get_user_model()
        self.user = User.objects.create_user(
            username='manager_3',
            password='12345678asd',
            is_staff=True
        )

        self.client.login(username='manager_3', password='12345678asd')

        self.brand = Brand.objects.create(
            product_name='TestBrand',
            fuel_tank_capacity=50,
            country_of_origin='TestCountry',
            car_class='A',
            maximum_load_kg=1000,
            number_of_passengers=4
        )

        request = HttpRequest()
        self.csrf_token = get_token(request)
        self.client.cookies['csrftoken'] = self.csrf_token

    def test_csrf_protection_works(self):
        response = self.client.post(
            '/api/v1/vehicles/',
            data=json.dumps({
                "plate_number": "X999XX178",
                "prod_date": "2025-01-01",
                "odometer": 0,
                "price": 1000000,
                "color": "Синий",
                "brand": self.brand.id
            }),
            content_type='application/json'
        )
        self.assertEqual(response.status_code, HTTPStatus.FORBIDDEN)

    def test_csrf_with_wrong_token(self):
        response = self.client.post(
            '/api/v1/vehicles/',
            data=json.dumps({
                "plate_number": "Z999ZZ178",
                "prod_date": "2025-01-01",
                "odometer": 0,
                "price": 1000000,
                "color": "Зеленый",
                "brand": self.brand.id
            }),
            content_type='application/json',
            HTTP_X_CSRFTOKEN='WRONG_TOKEN_123'
        )
        self.assertEqual(response.status_code, HTTPStatus.FORBIDDEN)

    def test_get_request_works(self):
        response = self.client.get('/api/v1/vehicles/')
        self.assertEqual(response.status_code, HTTPStatus.OK)
```



## 1.2. Цепочка вызовов

В отчёте по автопарку расчёт проходит по цепочке: `build_report()` вызывает `group_points()`, а затем `calculate_distance()`. Для этого случая группировку и расчёт можно держать в одном методе построения отчёта.

Было:

```python
def calculate_distance(self, points):
    """Считает суммарный пробег по списку точек."""
    distance = 0.0
    prev_point = None

    for point in points:
        if not point.point:
            continue

        current_coords = (point.point.y, point.point.x)
        if prev_point:
            prev_coords = (prev_point.point.y, prev_point.point.x)
            distance += geodesic(prev_coords, current_coords).km

        prev_point = point

    return round(distance, 2)


def group_points(self, points):
    """Группирует точки по дню или месяцу."""
    grouped = {}

    for point in points:
        if self.report_type == "daily":
            period = point.timestamp.date()
        elif self.report_type == "monthly":
            period = point.timestamp.strftime("%Y-%m")
        else:
            period = "all"

        grouped.setdefault(
            (point.vehicle.plate_number, period),
            [],
        ).append(point)

    return grouped


def build_report(self, points, limit=None):
    grouped = self.group_points(points)
    distance = 0
    results = []

    for (plate_number, period), period_points in grouped.items():
        distance += self.calculate_distance(period_points)

        if distance == 0 or (limit is not None and distance < limit):
            continue

        results.append({
            "vehicle": plate_number,
            "duration": str(period),
            "value": distance,
            "report_type": self.report_type,
        })

    return results
```

Стало:

```python
def build_report(self, points, limit=None):
    grouped = {}

    for point in points:
        if self.report_type == "daily":
            period = point.timestamp.date()
        elif self.report_type == "monthly":
            period = point.timestamp.strftime("%Y-%m")
        else:
            period = "all"

        key = (point.vehicle.plate_number, period)
        grouped.setdefault(key, []).append(point)

    results = []

    for (plate_number, period), period_points in grouped.items():
        distance = 0.0
        previous_point = None

        for point in period_points:
            if not point.point:
                continue

            current_coords = (point.point.y, point.point.x)
            if previous_point:
                previous_coords = (
                    previous_point.point.y,
                    previous_point.point.x,
                )
                distance += geodesic(
                    previous_coords,
                    current_coords,
                ).km

            previous_point = point

        distance = round(distance, 2)

        if distance == 0 or (limit is not None and distance < limit):
            continue

        results.append({
            "vehicle": plate_number,
            "duration": str(period),
            "value": distance,
            "report_type": self.report_type,
        })

    return results
```

Теперь построение отчёта не прыгает между тремя методами. Заодно расстояние считается отдельно для каждой машины и периода, а не накапливается между строками отчёта.

## 1.3. Слишком много параметров

В `EnterpriseExporter._serialize_vehicle()` передаются автомобиль, автопарк и три коллекции. Всего у метода пять рабочих параметров, не считая `self`.

Было:

```python
def _serialize_vehicle(
    self,
    vehicle,
    enterprise,
    drivers_map,
    brands_map,
    trips_data,
):
    vehicle_guid = make_guid("Vehicle", vehicle.id)

    if vehicle.brand:
        brand_guid = make_guid("Brand", vehicle.brand.id)
        brands_map[brand_guid] = {
            "id": brand_guid,
            "product_name": vehicle.brand.product_name,
            "car_class": vehicle.brand.car_class,
            "fuel_tank_capacity": vehicle.brand.fuel_tank_capacity,
            "maximum_load_kg": vehicle.brand.maximum_load_kg,
            "country_of_origin": vehicle.brand.country_of_origin,
            "number_of_passengers": vehicle.brand.number_of_passengers,
        }
    else:
        brand_guid = None

    driver_guids = []

    for driver in vehicle.drivers.all():
        driver_guid = make_guid("Driver", driver.id)
        drivers_map[driver_guid] = {
            "id": driver_guid,
            "full_name": driver.full_name,
            "salary": driver.salary,
            "is_active": driver.is_active,
        }
        driver_guids.append(driver_guid)

    for trip in vehicle.vehicletrip_set.all():
        trips_data.append({
            "id": make_guid("VehicleTrip", trip.id),
            "vehicle_id": vehicle_guid,
            "start_timestamp": (
                trip.start_timestamp.isoformat()
                if trip.start_timestamp else None
            ),
            "end_timestamp": (
                trip.end_timestamp.isoformat()
                if trip.end_timestamp else None
            ),
        })

    return {
        "id": vehicle_guid,
        "production_date": (
            vehicle.prod_date.isoformat()
            if vehicle.prod_date else None
        ),
        "purchase_date": (
            vehicle.car_purchase_time.isoformat()
            if vehicle.car_purchase_time else None
        ),
        "odometer": vehicle.odometer,
        "price": vehicle.price,
        "color": vehicle.color,
        "plate_number": vehicle.plate_number,
        "brand_id": brand_guid,
        "enterprise_id": make_guid("Enterprise", enterprise.id),
        "drivers": driver_guids,
    }
```

Стало: связанные данные экспорта собраны в один контекст, метод получает автомобиль и контекст.

```python
from dataclasses import dataclass, field


@dataclass
class ExportContext:
    enterprise: Enterprise
    drivers: dict = field(default_factory=dict)
    brands: dict = field(default_factory=dict)
    trips: list = field(default_factory=list)


def _serialize_vehicle(self, vehicle, context: ExportContext):
    enterprise = context.enterprise
    drivers_map = context.drivers
    brands_map = context.brands
    trips_data = context.trips

    vehicle_guid = make_guid("Vehicle", vehicle.id)

    if vehicle.brand:
        brand_guid = make_guid("Brand", vehicle.brand.id)
        brands_map[brand_guid] = {
            "id": brand_guid,
            "product_name": vehicle.brand.product_name,
            "car_class": vehicle.brand.car_class,
            "fuel_tank_capacity": vehicle.brand.fuel_tank_capacity,
            "maximum_load_kg": vehicle.brand.maximum_load_kg,
            "country_of_origin": vehicle.brand.country_of_origin,
            "number_of_passengers": vehicle.brand.number_of_passengers,
        }
    else:
        brand_guid = None

    driver_guids = []

    for driver in vehicle.drivers.all():
        driver_guid = make_guid("Driver", driver.id)
        drivers_map[driver_guid] = {
            "id": driver_guid,
            "full_name": driver.full_name,
            "salary": driver.salary,
            "is_active": driver.is_active,
        }
        driver_guids.append(driver_guid)

    for trip in vehicle.vehicletrip_set.all():
        trips_data.append({
            "id": make_guid("VehicleTrip", trip.id),
            "vehicle_id": vehicle_guid,
            "start_timestamp": (
                trip.start_timestamp.isoformat()
                if trip.start_timestamp else None
            ),
            "end_timestamp": (
                trip.end_timestamp.isoformat()
                if trip.end_timestamp else None
            ),
        })

    return {
        "id": vehicle_guid,
        "production_date": (
            vehicle.prod_date.isoformat()
            if vehicle.prod_date else None
        ),
        "purchase_date": (
            vehicle.car_purchase_time.isoformat()
            if vehicle.car_purchase_time else None
        ),
        "odometer": vehicle.odometer,
        "price": vehicle.price,
        "color": vehicle.color,
        "plate_number": vehicle.plate_number,
        "brand_id": brand_guid,
        "enterprise_id": make_guid("Enterprise", enterprise.id),
        "drivers": driver_guids,
    }
```

Вызов тоже становится короче:

```python
context = ExportContext(enterprise=enterprise)

vehicle_data = self._serialize_vehicle(
    vehicle=vehicle,
    context=context,
)

brands_map = context.brands
drivers_map = context.drivers
trips_data = context.trips
```

## 1.4. Несколько методов решают одну задачу по-разному

У дневного и месячного отчётов повторяется один и тот же метод построения ключа кэша. В месячном отчёте скопирован префикс `enterprise_daily`, поэтому ключи обоих отчётов совпадают.

Было:

```python
class EnterpriseDailyReportAPIView(BaseFleetReportAPIView):
    report_type = "daily"

    def get_cache_key(self, request, limit):
        user = request.user
        vehicle_ids = ",".join(sorted(request.GET.getlist("vehicle_ids")))
        start = request.GET.get("start")
        end = request.GET.get("end")

        return (
            f"enterprise_daily:{user.id}:"
            f"{vehicle_ids}:{start}:{end}:{limit}"
        )


class EnterpriseMonthlyReportAPIView(BaseFleetReportAPIView):
    report_type = "monthly"

    def get_cache_key(self, request, limit):
        user = request.user
        vehicle_ids = ",".join(sorted(request.GET.getlist("vehicle_ids")))
        start = request.GET.get("start")
        end = request.GET.get("end")

        return (
            f"enterprise_daily:{user.id}:"
            f"{vehicle_ids}:{start}:{end}:{limit}"
        )
```

Стало: общий метод один, а тип отчёта задаётся классом.

```python
class BaseFleetReportAPIView(APIView):
    report_type = "unknown"

    def get_cache_key(self, request, limit):
        user = request.user
        vehicle_ids = ",".join(sorted(request.GET.getlist("vehicle_ids")))
        start = request.GET.get("start")
        end = request.GET.get("end")

        return (
            f"enterprise_{self.report_type}:{user.id}:"
            f"{vehicle_ids}:{start}:{end}:{limit}"
        )


class EnterpriseDailyReportAPIView(BaseFleetReportAPIView):
    report_type = "daily"


class EnterpriseMonthlyReportAPIView(BaseFleetReportAPIView):
    report_type = "monthly"
```

Повтор ушёл, ключи для дневного и месячного отчётов теперь отличаются.

## 1.5. Метод загружает лишние данные

В `EnterpriseExporter._collect_data()` поездки заранее загружаются всегда. JSON-экспорт их использует, CSV-экспорт — нет. В итоге CSV запускает лишний запрос и загружает данные, которые ему не нужны.

Было:

```python
def _collect_data(self, enterprise_id):
    enterprise = get_object_or_404(
        Enterprise,
        id=enterprise_id,
    )

    vehicles = (
        Vehicle.objects
        .filter(enterprise=enterprise)
        .select_related("brand")
        .prefetch_related(
            "drivers",
            "vehicletrip_set",
        )
    )

    return enterprise, vehicles
```

Стало: поездки загружаются только по запросу JSON-экспорта.

```python
def _collect_data(self, enterprise_id, *, include_trips=False):
    enterprise = get_object_or_404(
        Enterprise,
        id=enterprise_id,
    )

    vehicles = (
        Vehicle.objects
        .filter(enterprise=enterprise)
        .select_related("brand")
        .prefetch_related("drivers")
    )

    if include_trips:
        vehicles = vehicles.prefetch_related("vehicletrip_set")

    return enterprise, vehicles
```

```python
# JSON-экспорт использует поездки.
enterprise, vehicles = self._collect_data(
    enterprise_id,
    include_trips=True,
)

# CSV-экспорт поездки не использует.
enterprise, vehicles = self._collect_data(enterprise_id)
```

Это пример лишней загрузки связанных данных. Если преподаватель трактует «чрезмерный результат» строго как лишние поля в возвращаемом значении метода, этот пример лучше так и обозначить, а не выдавать за точное совпадение.
