# VehicleMockAPI

A static mock REST API built for the **Simple Energy Vehicle Dashboard – iOS Technical Assignment**.

This repository provides predefined electric vehicle data in JSON format, hosted through GitHub Raw URLs. It is designed to help iOS developers integrate and test vehicle listing, pagination, vehicle details, and dashboard UI functionality without requiring a backend server.

## Features

- **50 predefined electric vehicles** – Includes Simple One and Simple Ultra models.
- **Paginated vehicle listing** – 10 vehicle records per page across 5 pages.
- **Individual vehicle details** – Fetch vehicle information using its unique ID.
- **Vehicle specifications** – Battery percentage, estimated range, current speed, and odometer.
- **Connectivity status** – Online / Offline status.
- **Last updated timestamp** – Vehicle data update information.
- **Vehicle images** – Image URLs for Simple One and Simple Ultra.
- **Static JSON hosting** – Accessible through GitHub Raw URLs.
- **No backend setup required** – Suitable for local development and testing.

## Repository Structure

```text
VehicleMockAPI/
│
├── vehicles/
│   ├── vehicles_all.json
│   ├── page1.json
│   ├── page2.json
│   ├── page3.json
│   ├── page4.json
│   └── page5.json
│
├── vehicle-details/
│   ├── 1.json
│   ├── 2.json
│   ├── ...
│   └── 50.json
│
└── images/
    ├── simpleone.png
    └── simpleultra.png
```

## API Endpoints

**Base URL**

```text
https://raw.githubusercontent.com/jothimariyappan/VehicleMockAPI/main
```

### 1. Get All Vehicles

Returns all 50 vehicle records.

```http
GET /vehicles/vehicles_all.json
```

[View All Vehicles](https://raw.githubusercontent.com/jothimariyappan/VehicleMockAPI/main/vehicles/vehicles_all.json)

### 2. Get Paginated Vehicles

Returns 10 vehicle records per page.

| Page | Endpoint |
|---|---|
| 1 | `/vehicles/page1.json` |
| 2 | `/vehicles/page2.json` |
| 3 | `/vehicles/page3.json` |
| 4 | `/vehicles/page4.json` |
| 5 | `/vehicles/page5.json` |

Example:

```http
GET /vehicles/page1.json
```

[View Page 1](https://raw.githubusercontent.com/jothimariyappan/VehicleMockAPI/main/vehicles/page1.json)

### 3. Get Vehicle Details

Fetch an individual vehicle using its ID.

```http
GET /vehicle-details/{id}.json
```

Example:

```http
GET /vehicle-details/15.json
```

[View Vehicle ID 15](https://raw.githubusercontent.com/jothimariyappan/VehicleMockAPI/main/vehicle-details/15.json)

### 4. Vehicle Images

| Model | Image URL |
|---|---|
| Simple One | `https://raw.githubusercontent.com/jothimariyappan/VehicleMockAPI/main/images/simpleone.png` |
| Simple Ultra | `https://raw.githubusercontent.com/jothimariyappan/VehicleMockAPI/main/images/simpleultra.png` |

## Vehicle Data Fields

Each vehicle record contains the following information:

| Field | Description |
|---|---|
| `id` | Unique vehicle identifier |
| `name` | Vehicle name |
| `model` | Vehicle model |
| `battery` | Battery percentage |
| `range` | Estimated remaining range |
| `speed` | Current vehicle speed |
| `odometer` | Total distance travelled |
| `status` | Online / Offline |
| `lastUpdated` | Last updated timestamp |
| `imageURL` | Vehicle image URL |

## iOS Integration

The JSON endpoints can be consumed by SwiftUI applications using:

- SwiftUI – User interface development.
- URLSession – HTTP networking.
- Codable – JSON decoding.
- Combine – Reactive data handling and API response management.

The static JSON files can be accessed using HTTP GET requests.

Example:

```swift
let url = URL(
    string: "https://raw.githubusercontent.com/jothimariyappan/VehicleMockAPI/main/vehicles/page1.json"
)!
```

Use a `URLSession` data task to retrieve the JSON response and decode it into your vehicle model using `Codable`.

## Pagination

The repository provides five static JSON files, each containing 10 vehicle records.

The iOS application can implement client-side pagination by requesting the next page when the user scrolls towards the end of the current vehicle list.

## Limitations

This repository is intended only for development and testing.

- Data is static and does not update dynamically.
- No authentication or authorization is implemented.
- No server-side filtering, sorting, or pagination logic.
- No POST, PUT, PATCH, or DELETE operations.
- Vehicle telemetry is simulated using predefined values.
- GitHub Raw is used for hosting static JSON and image assets, not as a production API server.

## Purpose

This mock API was created to support the Simple Energy Vehicle Dashboard iOS technical assignment, focusing on API consumption, JSON decoding, pagination, SwiftUI presentation, and vehicle detail navigation.

**Repository:** [VehicleMockAPI – GitHub](https://github.com/jothimariyappan/VehicleMockAPI)

**Note:** This project is a static mock data source and is not affiliated with or an official API of Simple Energy.
