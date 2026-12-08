# Public hand package verification

The archive contains 822 files. The published SHA-256 digest is in the adjacent checksum file. The package uses the project's printed fingertip, the project's simplified motor housing, and project-owned hand geometry. The public ZIP excludes the private sensor adapter code and vendor files.

The printed fingertip STL has 2,000 triangles. Its triangle coordinates agree with the project SolidWorks part within 0.00002 mm. The STL SHA-256 digest is `7111c9791ed3da81a31df971f62cedcb3c009f073a452f714f4f81153962555f`. The STEP SHA-256 digest in the archive is `fd2be0ee0e44d98ae8868a098401a605c7a8dbfc55138f992ef91c9982010120`.

A clean extraction resolved all USD dependencies within the package. The hand passed 48 mandatory Isaac Sim Robot Assets checks. All four printed tips passed contact and release tests. The URDF references 795 mesh files. Its link transforms matched the USD in 17 test poses.
