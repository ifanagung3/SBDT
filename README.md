# SBDT - Tugas Proyek Terintegrasi

**Implementasi & Integrasi Distributed Relational Database, Single Sign-On (SSO), dan Inference Model Menggunakan Docker & Kubernetes**

Studi kasus: 201 Auto Garage
Mata kuliah: Sistem Basis Data Terdistribusi, Semester Ganjil 2026-2027
Mahasiswa: Ifan Agung Arisadi / 20230801162
Dosen: Imam Sutanto, S.Kom, M.Kom

Seluruh implementasi ada di folder [`uts-sbdt/`](uts-sbdt/):

- [`uts-sbdt/README.md`](uts-sbdt/README.md): arsitektur, pemetaan tahap tugas, dan cara menjalankan.
- [`uts-sbdt/VALIDATION.md`](uts-sbdt/VALIDATION.md): ringkasan hasil pengujian dan bukti asli.
- `uts-sbdt/backend/`: FastAPI, model Random Forest, Dockerfile multi-stage.
- `uts-sbdt/database/`: migrasi SQL dan skrip primary/replica PostgreSQL.
- `uts-sbdt/kubernetes/`: StatefulSet, PVC, Service, ConfigMap/Secret, Ingress.
- `uts-sbdt/docker-compose.yml`: orkestrasi lokal.
- `uts-sbdt/validation-evidence/`: output pengujian dan screenshot asli.

Dataset model diadaptasi dari repositori [201-AutoGarage](https://github.com/ifanagung3/201-AutoGarage).
