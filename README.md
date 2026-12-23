# Spring Boot, Quartz, Unix, GitHub Actions & AWS Cron Cheatsheet

[![Interactive Cron Studio](https://img.shields.io/badge/Interactive_Tester-devschema.dev%2Fcron-4F46E5?style=flat-square)](https://devschema.dev/cron)
[![License: MIT](https://img.shields.io/badge/License-MIT-10B981?style=flat-square)](./LICENSE)

A practical, production-tested cron expression cheatsheet for **Java (Spring `@Scheduled` & Quartz Scheduler)**, **Linux / Kubernetes**, **GitHub Actions**, and **AWS EventBridge**—highlighting the subtle cross-dialect differences that cause real production incidents.

> **Interactive Browser-Local Tester:** Test, validate, auto-convert across all 5 dialects, and preview timezone-aware next 10 run times (100% client-side, zero uploads) at **[devschema.dev/cron](https://devschema.dev/cron)**.

---

## 1. Quick Dialect Comparison (Avoid Production Bugs)

| Dialect | Fields | Field Order | Sunday Numbering | Supports `?` / `L` / `W` / `#` | Default Timezone |
| :--- | :---: | :--- | :--- | :---: | :--- |
| **Unix / Linux / K8s** | 5 | `min hr dom mon dow` | `0` or `7` = SUN, `1` = MON | No | Host / `spec.timeZone` |
| **Spring `@Scheduled`** | 6 | `sec min hr dom mon dow` | `0` or `7` = SUN, `1` = MON | Yes (Spring 5.3+) | Server JVM / `zone` attr |
| **Quartz Scheduler** | 6–7 | `sec min hr dom mon dow [yr]` | **`1` = SUN, `2` = MON .. `7` = SAT** | Yes (`?` required) | JVM / `Trigger` TZ |
| **GitHub Actions** | 5 | `min hr dom mon dow` | `0` = SUN, `1` = MON | No (min 5 min) | **Always UTC** |
| **AWS EventBridge** | 6 | `min hr dom mon dow yr` | **`1` = SUN, `2` = MON .. `7` = SAT** | Yes (`?` required) | UTC (Rules) / IANA (Scheduler) |

### The #1 Silent Cron Bug: `1-5` Is NOT Always Monday–Friday!

- In **Unix / Spring**: `0 0 9 * * 1-5` = **Monday through Friday** at 9:00 AM.
- In **Quartz / AWS**: `0 0 9 ? * 1-5` = **Sunday through Thursday** at 9:00 AM!

**Rule of thumb:** Always write 3-letter weekday abbreviations (`MON-FRI`, `MON`, `SUN`)—they evaluate identically in every dialect.

---

## 2. Production-Ready Schedule Table

| Schedule | Unix / K8s / GitHub (5-field) | Spring `@Scheduled` (6-field) | Quartz Scheduler (6-field) | AWS EventBridge (6-field) | Interactive Preview |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Every minute | `* * * * *` | `0 * * * * *` | `0 * * * * ?` | `* * * * ? *` | [Test](https://devschema.dev/cron/every-minute) |
| Every 5 minutes | `*/5 * * * *` | `0 */5 * * * *` | `0 0/5 * * * ?` | `0/5 * * * ? *` | [Test Spring](https://devschema.dev/cron/spring-every-5-minutes) · [Quartz](https://devschema.dev/cron/quartz-every-5-minutes) |
| Every 10 minutes | `*/10 * * * *` | `0 */10 * * * *` | `0 0/10 * * * ?` | `0/10 * * * ? *` | [Test](https://devschema.dev/cron/every-10-minutes) |
| Every 15 minutes | `*/15 * * * *` | `0 */15 * * * *` | `0 0/15 * * * ?` | `0/15 * * * ? *` | [Test](https://devschema.dev/cron/every-15-minutes) |
| Every 30 minutes | `*/30 * * * *` | `0 */30 * * * *` | `0 0/30 * * * ?` | `0/30 * * * ? *` | [Test](https://devschema.dev/cron/every-30-minutes) |
| Every hour | `0 * * * *` | `0 0 * * * *` | `0 0 * * * ?` | `0 * * * ? *` | [Test Spring](https://devschema.dev/cron/spring-every-hour) · [AWS](https://devschema.dev/cron/aws-eventbridge-every-hour) |
| Every 6 hours | `0 */6 * * *` | `0 0 */6 * * *` | `0 0 0/6 * * ?` | `0 */6 * * ? *` | [Test](https://devschema.dev/cron/every-6-hours) |
| Daily at midnight | `0 0 * * *` | `0 0 0 * * *` | `0 0 0 * * ?` | `0 0 * * ? *` | [Test Spring](https://devschema.dev/cron/spring-daily-midnight) · [GitHub](https://devschema.dev/cron/github-actions-daily) |
| Daily at 2:00 AM | `0 2 * * *` | `0 0 2 * * *` | `0 0 2 * * ?` | `0 2 * * ? *` | [Test](https://devschema.dev/cron/every-day-at-2am) |
| Weekdays at 9:00 AM | `0 9 * * MON-FRI` | `0 0 9 * * MON-FRI` | `0 0 9 ? * MON-FRI` | `0 9 ? * MON-FRI *` | [Test Spring](https://devschema.dev/cron/spring-weekdays-9am) · [AWS](https://devschema.dev/cron/aws-eventbridge-weekdays-9am) |
| Business hours (9–5) | `0 9-17 * * MON-FRI` | `0 0 9-17 * * MON-FRI` | `0 0 9-17 ? * MON-FRI` | `0 9-17 ? * MON-FRI *` | [Test](https://devschema.dev/cron/every-weekday-business-hours) |
| Every Monday at 8 AM | `0 8 * * MON` | `0 0 8 * * MON` | `0 0 8 ? * MON` | `0 8 ? * MON *` | [Test](https://devschema.dev/cron/every-monday-at-8am) |
| 1st day of month | `0 0 1 * *` | `0 0 0 1 * *` | `0 0 0 1 * ?` | `0 0 1 * ? *` | [Test](https://devschema.dev/cron/first-day-of-month) |
| Last day of month | *(shell check)* | `0 0 23 L * *` | `0 0 23 L * ?` | `0 23 L * ? *` | [Test Quartz](https://devschema.dev/cron/quartz-last-day-of-month) |
| 1st business day (9 AM) | *(not supported)* | `0 0 9 1W * *` | `0 0 9 1W * ?` | `0 9 1W * ? *` | [Test Quartz](https://devschema.dev/cron/quartz-first-weekday-of-month) |
| 2nd Monday (10 AM) | *(not supported)* | `0 0 10 * * MON#2` | `0 0 10 ? * MON#2` | `0 10 ? * MON#2 *` | [Test Quartz](https://devschema.dev/cron/quartz-second-monday-of-month) |
| Quarterly (Jan/Apr/Jul/Oct 1) | `0 0 1 1,4,7,10 *` | `0 0 0 1 1,4,7,10 *` | `0 0 0 1 1,4,7,10 ?` | `0 0 1 1,4,7,10 ? *` | [Test](https://devschema.dev/cron/every-quarter) |

---

## 3. Spring Boot Production Tips

### Always Pin `zone` Explicitly
Docker containers usually run in `UTC`, while local dev machines run in local time. Always specify `zone`:

```java
@Component
public class BillingJobs {

    @Scheduled(cron = "${app.jobs.daily-close:0 0 0 * * *}", zone = "America/New_York")
    public void runDailyClose() {
        // Externalized cron with safe fallback & explicit IANA timezone
    }
}
```

### Beware Daylight Saving Time (DST) Between 02:00 and 02:59
In US and European timezones, `02:00–02:59` is skipped on Spring-Forward Sunday and occurs twice on Fall-Back Sunday. For local-time jobs, prefer `UTC` or schedule after `03:15 AM`.

### Prevent Duplicate Runs Across Kubernetes Pods
Spring's `@Scheduled` runs independently on **every** replica. For multi-pod deployments, pair `@Scheduled` with [ShedLock](https://github.com/lukas-krecan/ShedLock) (JDBC/Redis) or use Quartz Cluster mode / Kubernetes `CronJob`.

---

## 4. More Free Browser-Local Backend Tools

If you work with Java, Spring Boot, SQL, or cloud APIs, check out the companion zero-upload utilities on **[DevSchema](https://devschema.dev)**:

- **[SQL `CREATE TABLE` → Jakarta JPA Entity Converter](https://devschema.dev/convert/sql-to-jpa-entity)** (uses `@Getter`/`@Setter` + `@Setter(AccessLevel.NONE)` on `@Id` instead of `@Data`)
- **[JSON → Java 17/21 Record Converter](https://devschema.dev/convert/json-to-java-record)** (with Jackson `@JsonProperty`, `UUID`, and `java.time`)
- **[AI-Safe Log & Stacktrace Secret Sanitizer](https://devschema.dev/sanitize)** (redacts JDBC URLs, JWTs, Bearer tokens, PEM keys, AWS/Stripe keys locally with 1-click reply restore)

---

## License

MIT — feel free to fork, star, or share with your team.
