# gms_assert Advanced Package

<!-- md-trans-meta sourceCommit=unknown translatedAt=2026-12-15T09:40:54.764Z pushedAt=2026-12-18T08:19:17.017Z nl=2 -->

## Availability

This feature has been available since openGauss 7.0.0-RC1.

## Introduction

This feature implements the [GMS_ASSERT Advanced Package](https://atomgit.com/opengauss/openGauss-server/blob/master/docs/en/extension_reference/gms_stats.md), which is used to validate the properties of input values.

## Customer Benefits

- gms_assert can be used to validate input values, preventing issues such as SQL injection.

## Feature Description

- The plug-in is created by using the CREATE EXTENSION command.
- The gms_assert package can be used to validate the properties of input values, including validating strings (whether quotes are used correctly) and validating the validity of database object names.

## Feature Enhancement

None.

## Performance Enhancements

None.

## Feature Constraints

- The plug-in can be loaded only by using the `create extension` command.

## Dependencies

None.
