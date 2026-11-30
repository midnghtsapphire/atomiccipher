# Plates audit prompt

```
Audit the attached folder of GORILA volume 5 plate images.
For each image: (1) compute its SHA-256 hash, (2) map it to its
corpus record ID from filename/metadata where identifiable,
(3) flag quality — sharp / blurred / unusable — based on whether
inscription signs are legible. Output one table: plate number,
filename, hash, quality flag, mapped record. Do not modify the
original files. Do not generate or substitute synthetic images.
Report totals: usable vs unusable, unmapped files, missing
plates within 1–281.
```
