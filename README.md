# FINDETECT on Microsoft Fabric

![FINDETECT data engineering workflow](docs/screenshots/work-flow.png)

The FindetectRealtimeDB workspace connects the indetect-tx-stream Eventstream to the FindetectRealtimeDB KQL database in Eventhouse. The FINDETECT Decision Monitor dashboard and the verify end-to-end queryset use that database.

The repository includes four notebooks, two pipelines, two Lakehouses, an Eventhouse, a KQL database, an Eventstream, a dashboard and a queryset. The Lakehouses lakehouse_sliver and FindetectGold each have a Fabric-managed SQL analytics endpoint. Fabric creates those endpoints with the Lakehouses. Separate SQL scripts and table data are outside this export.

The definitions retain their original workspace references. To run them in another workspace, configure the connections and update the referenced item IDs.
