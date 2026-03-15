# 🚀 Kubernetes Volumes & Storage Lab

This project demonstrates different types of Kubernetes volumes and how
they are used.

------------------------------------------------------------------------

## 🧪 Part 1 --- emptyDir

-   Shared storage between containers
-   Data deleted when Pod is deleted

## 🧪 Part 2 --- hostPath

-   Mount node directory into Pod
-   Changes reflect immediately

## 🧪 Part 3 --- PersistentVolume (PV)

-   Created PV with 1Gi capacity
-   Status: Available

## 🧪 Part 4 --- PersistentVolumeClaim (PVC)

-   PVC requested 500Mi
-   Status: Bound to PV

## 🧪 Part 5 --- Pod with PVC

-   Data persisted after Pod deletion

## 🧪 Part 6 --- Multiple Volumes

-   emptyDir (memory)
-   PVC
-   ConfigMap

------------------------------------------------------------------------

## ✅ Conclusion

-   emptyDir → temporary
-   hostPath → node-based
-   PV + PVC → persistent storage

------------------------------------------------------------------------

## 🧑‍💻 Author

Ebrahim Ashraf
