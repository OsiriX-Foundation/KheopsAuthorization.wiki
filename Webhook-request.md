Request send by KHEOPS when a new series or a new study is add to an album or when a new user is add to the album.

***URL*** : `webhook url`

**Methode** : `POST`

**Header**

* `X-Kheops-Signature` : The HMAC hex digest of the `X-Kheops-Delivery`but will be a digest of the request body in the future. This header will be sent if the webhook is configured with a secret. The HMAC hex digest is generated using the sha1 hash function and the secret as the HMAC key.
* `X-Kheops-Attempt` : The request number `n/x`. `n` is the actual attempt and `x` is the maximum number of attempts.
* `X-Kheops-Delivery` : An ID to identify the delivery.

**Request body**

New user
```json
{
  "host": "https://demo.kheops.online",
  "album_id": "reHZU15WLi",
  "event_type": "NEW_USER",
  "event_time": "2020-01-24T10:13:13.360389300",
  "source": {
    "email": "user1@domain.com",
    "last_name": "user",
    "first_name": "one",
    "sub": "c2fd0b66-dac4-4b98-9341-d4f3b303bd4e",
    "is_admin": true
  },
  "is_manual_trigger": false,
  "new_user": {
    "email": "user2@domain.com",
    "last_name": "user",
    "first_name": "two",
    "sub": "baa88921-db53-4a59-80d3-7853da25e7f0",
    "is_admin": false
  }
}
```

New series
```json
{
  "host": "https://demo.kheops.online",
  "album_id": "cqir6dUDBC",
  "event_type": "NEW_SERIES",
  "event_time": "2020-01-24T09:23:06.912",
  "source": {
    "email": "user1@domain.com",
    "last_name": "user",
    "first_name": "one",
    "sub": "c2fd0b66-dac4-4b98-9341-d4f3b303bd4e",
    "is_admin": true
  },
  "is_manual_trigger": false,
  "new_series": [
    {
      "modality": "CT",
      "series_description": "LL",
      "series_uid": "1.3.6.1.4.1.19291.2.1.2.2413568109772100001",
      "number_of_series_related_instance": 922
    }
  ],
  "new_study": {
    "patient_name": "ANEURIX",
    "study_uid": "2.16.840.1.113669.632.20.1211.10000744858",
    "study_date": "20080821",
    "study_description": "Vasculaire^Angio_MI (Adulte)",
    "patient_ID": "FhM2hk"
  }
}
```
New study
```json
{
  "host": "https://demo.kheops.online",
  "album_id": "cqir6dUDBC",
  "event_type": "NEW_SERIES",
  "event_time": "2020-01-24T09:25:51.746",
  "source": {
    "email": "user1@domain.com",
    "last_name": "user",
    "first_name": "one",
    "sub": "c2fd0b66-dac4-4b98-9341-d4f3b303bd4e",
    "is_admin": true
  },
  "is_manual_trigger": false,
  "new_series": [
    {
      "modality": "CT",
      "series_description": "\"LL - Calibrated\"",
      "series_uid": "1.2.276.0.7238010.5.1.3.0.36848.1378230634.93",
      "number_of_series_related_instance": 1
    },
    {
      "modality": "CT",
      "series_description": "\"LL - Calibrated\"",
      "series_uid": "1.2.276.0.7238010.5.1.3.0.41064.1378234874.1",
      "number_of_series_related_instance": 1
    },
    {
      "modality": "CT",
      "series_description": "LL",
      "series_uid": "1.3.6.1.4.1.19291.2.1.2.2413568109772100001",
      "number_of_series_related_instance": 922
    },
    {...}
  ],
  "new_study": {
    "patient_name": "ANEURIX",
    "study_uid": "2.16.840.1.113669.632.20.1211.10000744858",
    "study_date": "20080821",
    "study_description": "Vasculaire^Angio_MI (Adulte)",
    "patient_ID": "FhM2hk"
  }
}
```

If the new series come from a report provider, the following part is added to the json
```json
  "report_provider": {
    "name": "report provider name",
    "client_id": "OOjTXlQdrFwyi1vJfOh1na"
  }
```