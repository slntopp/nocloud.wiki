# Definitions

This page containes certain Terms used in NoCloud Project

## Billing

The definitions dedicated to Billing part of the Platform.

### NCU

NCU is NoCloud Unit. It's a currency-less unit used to calculate balance and prices for [Billing Plans](Billing-Plans). In your setup you can treat it as some particular currency($ / € / etc) or convert it any other way.

## Infrastructure

### Driver

* Driver is a container, which does implement particular API ([reference](https://github.com/slntopp/nocloud/tree/master/pkg/drivers/instance/vanilla)).

* Driver is needed to integrate a third-party service into NoCloud.
* Driver handles Tests(Checks) during creation of ServicesProviders, Instances and Instances Groups.
* Driver handles Creation of Instances And Instances Groups
* Driver handles the particular methods required by the platform core logic (like Monitoring, Suspend/Unsuspend)
