---
description: 本文介绍 openGauss 两地三中心跨Region容灾 的相关内容，涵盖 可获得性、特性简介 等内容。
keywords: [openGauss, 两地三中心跨Region容灾, 数据库管理, 可获得性, 特性简介]
---

# 两地三中心跨Region容灾

## 方案速览

| 项 | 说明 |
|----|------|
| 适用场景 | 跨地域容灾，主机房极端灾难时备机房可接管 |
| 中心数 | 典型两地三中心；亦支持仅两中心的双集群部署 |
| 集群形态 | 双集群（流式容灾） |
| 复制方式 | 基于流式复制（`gs_sdr`） |
| 是否支持自动切换 | 否 |
| 依赖组件 | CM、`gs_sdr`（3.1.0 起） |

## 可获得性

本特性自openGauss 3.1.0版本开始引入。

## 特性简介

openGauss 3.1.0支持两地三中心跨Region容灾。同一套流式双集群能力也可用于[同城双中心 / 两地双中心](dual_center_dual_cluster_streaming_dr.md)部署。

## 客户价值

业务需要底层数据库提供跨地域的容灾能力，来保证极端灾难情况下数据的安全和可用性。

## 特性描述

金融、银行业对数据的安全有着较高的要求，当发生火灾，地震，战争等极端灾难情况下，需要保证数据的安全性，因此需要采取跨地域的容灾的方案。跨地域容灾通常是指主备数据中心距离在200KM以上的情况，主机房在发生以上极端灾难的情况下，备机房的数据还具备能继续提供服务的能力。本特性的目的是提供一套支持openGauss跨地域容灾的解决方案。

该特性当前提供以下解决方案：

- [基于流式复制的异地容灾解决方案](disaster_recovery_solution_based_on_streaming_replication.md)（从openGauss 3.1.0版本开始提供该解决方案）。
- [双中心双集群流式容灾解决方案](dual_center_dual_cluster_streaming_dr.md)（同城双中心、两地双中心拓扑说明与部署步骤）。

## 特性增强

openGauss 3.1.0版本针对两地三中心跨Region容灾特性新增[基于流式复制的异地容灾解决方案](./disaster_recovery_solution_based_on_streaming_replication.md)。

- 支持灾备数据库failover。
- 支持容灾主备数据库实例计划内switchover。

## 依赖关系

无。
