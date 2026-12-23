# Week 8 AWS Elastic Beanstalk Deployment Evidence

- **Student Name:** Nikhilesh Maharjan
- **Student ID:** 77576121
- **AWS Region:** `ap-southeast-2` (Sydney)
- **Elastic Beanstalk URL:** `http://week8restcalculator-env.eba-h3yfwnqb.ap-southeast-2.elasticbeanstalk.com/`
- **POST `/api/calculate` Tested:** Yes. HTTP 201 with `{"operation":"power","a":3.0,"b":2.0,"result":9.0,"timestamp":"2026-12-23T08:08:24.346073036Z"}`.
- **Cleanup Confirmed (EB Environment Terminated):** Yes. AWS confirmed environment termination and application deletion after the live test.

## Reflection & Observations

1. `GET /api/{operation}` calculates a result without changing history. Repeating the same GET leaves the service state unchanged. Each successful `POST /api/calculate` appends a new history entry, so repeating it can create additional records.
2. `RestApiClient` sent `power` with inputs 3 and 2 to the deployed AWS URL. The POST returned HTTP 201 and a result of 9.0. The client's follow-up `GET /api/history` returned HTTP 200 with the same operation, inputs, result, and timestamp. The AWS health endpoint also returned `status: ok`.
3. HTTP 200 indicates that a read or calculation returned successfully. HTTP 201 indicates that a successful POST created a history record. HTTP 400 tells the caller that an input such as division by zero or an unknown operation was rejected, and the response includes an error message.
4. `mvn clean package` built `calculator-api-1.0.0.jar` in a Corretto 21 GitHub Actions runner. The local Windows command runner blocked loopback networking, so I ran the README's smoke test on the runner and uploaded the tested JAR to a single-instance Corretto 21 environment on Amazon Linux 2023.
5. I checked the successful termination event and refreshed the Sydney application list to verify that the Week 8 application was gone.
