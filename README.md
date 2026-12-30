# Meter Billing

A small energy billing system built with .NET, Blazor and SQL Server.

It imports meter readings, calculates customer bills, and handles tariff
changes that start on a set date, without altering bills already issued.

This is a personal learning project. All data in it is made up.

## What it is designed to demonstrate

- C# and .NET 10, with a Blazor frontend
- SQL Server with Entity Framework Core, plus a stored procedure
- Importing large volumes of data quickly, measured before and after tuning
- Date-based business rules that leave past bills unchanged
- Unit tests for the billing calculations
- A repeatable local setup using Docker

## Features

- [ ] Customers, meters, readings and tariffs stored in SQL Server
- [ ] Bill calculation, with unit tests
- [ ] Bulk import of one million generated readings, with timings
- [ ] Billing run as a stored procedure
- [ ] Tariff changes that apply from a set date
- [ ] Blazor screens to view meters, readings and bills

## Decisions and trade-offs

| Decision | Why | Trade-off |
| --- | --- | --- |
| .NET 10 rather than .NET 11 | Long Term Support release, more established and widely asked for by employers. Both are supported until November 2028. | Misses the newest .NET and C# features |
| SQL Server in a Docker container | SQL Server does not run directly on macOS and a container gives everyone the same database setup | Needs Docker installed. The image is built for x86-64, so Apple silicon Macs have to emulate it |

## Issues and lessons

None to report yet.

## Running it

Instructions will be added once there is something to run.
