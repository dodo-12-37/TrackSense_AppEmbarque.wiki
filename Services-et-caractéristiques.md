Liste des services et de caractéristiques que va avoir l'application embarquée. Les UUID qui ont le format `0x0000` sont des UUID définis par convention.

Les éléments en **gras** sont terminés.

Format des dates : `23-12-2022T12:00:12`.

| **Service** | **UUID** | **Characteristic** | **UUID** | **Type** | **Unit** | **Format** |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Tracksense | 0x180A | Name | 0x2A00 | string |  |  |
|  |  | SerialNumber | 0x2A25 | string |  | ? |
|  |  | Firmware | 0x2A26 | string |  | `1.0` |
|  |  | Date | 0x2A2B | string |  | `hh:mm:ss` |
|  |  | MagneticDeclination | 0x2A2C | float |  |  |
|  |  | FormatSDCard | 19b40de6-76b9-46a4-9bcf-b677c2d04bb3 | bool |  |  |
|  |  | ResetTS | 85111c4f-7317-4e8d-b569-7fa1db1a7ee2 | bool |  |  |
| PlannedRide | 2799ed9d-f20b-4512-a7ea-43cc7195db97 | Id | 90beacd1-3942-4949-8cea-23c85a5b3e9b | string |  | `guid` |
|  |  | Name | 363d4016-2c45-4ed7-a8d0-4a99ef307db1 | string |  |  |
|  |  | Distance | a3e6f2da-7151-4969-a1a4-24f3348bbb30 | float | km |  |
|  |  | Points | 1a64ede9-7482-44f8-8d57-af62e78a8efc | string | csv | `id;lat;long;alt` |
|  |  | NumberOfPoints | 15f43047-b38a-4ed4-9a55-2b68687863d0 | int |  |  |
| **CompletedRide** | **62ffab64-3646-4fb9-88d8-541deb961192** | **Data** | **51656aa8-b795-427f-a96c-c4b6c57430dd** | **string** | **csv** | Statistiques : `id;PlannedRideId;MaxSpeed;AvgSpeed;DateBegin;DateEnd;Duration;Distance;NbOdPoints;NbOfFalls`<br>Point : `Step;Latitude;Longitude;Altitude;Temperature;Speed;Date;DurationInSecond` |
|  |  | **Notification** | **61656aa8-b795-427f-a96c-c4b6c57430dd** | **string OU int** |  | Depuis l'app. embarquée :`sending` pour informer de l'envoi.<br> Depuis l'app. mobile : `0` pour valider la réception des stats, `numéroPoint` pour valider la réception du point |
| Gyroscope | ab3a317e-dfab-48e1-941e-6c15d85513dd | AngleX | a8139aab-28f2-42c8-ad0e-5393ed32e95a | float | ? |  |
|  |  | AngleY | 3bccb762-72c1-46c7-b745-b8917e796915 | float | ? |  |
|  |  | AngleZ | 513c4017-7616-4eb5-bb1b-5b28d0648d77 | float | ? |  |
| Battery | 0x180F | Level | 0x2A19 | int | % |  |
| Accelerometer | 86f368c4-f476-4c88-9df9-2d9b6e4a8e69 | Fall | b125ee74-2d91-4fee-8e66-7ae6d26e770f | bool |  |  |
|  |  | AccelerationX | 9cacc9da-df29-450c-92de-f214353a8805 | float | m/s² |  |
|  |  | AccelerationY | ec13d6aa-f1a0-4b3d-87b7-b075537f79ca | float | m/s² |  |
|  |  | AccelerationZ | 4ecdb946-d241-4262-91a8-b84b8a9234f0 | float | m/s² |  |
| Meteo | 0x181A | Temperature | 0x2A1C | float | °C |  |
|  |  | Pressure | 0x2AA3 | float | kPa |  |
| Screen | 68c50cff-e5ad-4cb8-9541-997d42925f27 | Luminosity | 0x2B01 | int | ? |  |
|  |  | Rotation | 65000b05-c1a9-4dfb-a173-bdaa4a029bf6 | int |  | `0-90-180-270` |
|  |  | CanRotate | 6b0e790a-8972-4661-800c-b9fc38eba49d | bool |  |  |
| User | 0x2B37 | Name | 2ff21e0d-85e0-4571-9f1c-7b4b6ad11771 | string |  |  |
|  |  | HomeLatitude | 0x2AAE | float |  |  |
|  |  | HomeLongitude | 0x2AAF | float |  |  |
|  |  | Phone | d70449c6-c0d2-4a4a-9f10-fe6e4458f538 | string |  |  |
|  |  | Contacts | c0806bd8-f903-49a2-82c9-0521fff18f72 | string | csv | `name;phone` |
