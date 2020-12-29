## Spots

| Column Name | Data Type | Details      |
|-------------|-----------|--------------|
| id          | Integer   | PK, Not Null |
| name        | String    | Not Null     |
| description | Text      | Not Null     |
| longitude   | Numeric   | Not Null     |
| latitude    | Numeric   | Not Null     |
| street      | string    | Not Null     |
| state       | String    | Not Null     |
| zipcode     | Integer   | Not Null     |
| price       | Numeric   | Not Null     |
| occupancy   | Integer   | Not Null     |
| created_at  | Date      | Not Null     |


## Bookings

| Column Name | Data Type | Details      |
|-------------|-----------|--------------|
| id          | Integer   | PK, Not Null |
| spot_id     | Integer   | Not Null, FK |
| user_id     | Integer   | Not Null, FK |
| start_date  | Date      | Not Null     |
| end_date    | Date      | Not Null     |
| guest_num   | Integer   | Not Null     |

## Users
| Column Name | Data Type | Details          |
|-------------|-----------|------------------|
| id          | Integer   | PK, Not Null     |
| username    | string    | Not Null, Unique |
| email       | string    | Not Null, Unique |
| password    | string    | Not Null         |
| createdAt   | Date      | Not Null         |

## Images
| Column Name | Data Type | Details      |
|-------------|-----------|--------------|
| id          | Integer   | PK, Not Null |
| image_url   | string    | Not Null     |
| spot_id     | Integer   | Not Null, FK |