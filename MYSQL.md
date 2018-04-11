SE fakultet;
SELECT
mbtStud,
concat(imeStud,' ',prezStud) AS 'Ime i prezime'
FROM stud;/* 
zadatak 3.3.
SELECT imeStus FROM stud
GROUP BY imeStud
ORDER BY imeStud DESC;
zadatak 3.4.
SELECT mbrStud from ispit
WHERE sifPred=146;
zadatak 3.5.
SELCET
imeNastavnik,
prezNastavnik,
(koef+0.4)*800 AS 'Placa'
FROM nastavnik;
zadatak 3.6.
imeNastavnik,
prezNastavnik,
(koef+0.4)*800 AS 'Placa'
FROM nastavnik;
WHERE
( (koef+0.4)*800<3500) OR ((koef+0.4)*800>8000);
zadatak3.7.
SELECT
imeStud,prezStud
FROM
stud, ispit
WHERE
stud.mbrStud = ispit.mbrStud
AND
ocjena=1
AND
(sifPred BETWEEN 220 AND 240);
3.8.
SELECT DISTINCT imeStud, prezStud
FROM stud JOIN ispit ON stud.mbrSrud=ispit.mbrStud
WHERE ocjena=3;
zadatak 3.9.
SELECT nazPred
FROM pred
WHERE nazPred NOT IN
(SELECT DISTINCT nazPred
from pred, ispit
WHERE ispit.sifPred = pred.sifPred);
zadatak 3.10
SELECT DISTINCT nazPred
FROM pred JOIN ispit ON ispit.sifPred = pred.sifPred;
zadatak 3.11.
SELECT * FROM stud
WHERE
LEFT(ime Stud,1) IN ('a', 'e', 'i', 'o','u')
OR
RIGHT(imeStud,1) IN ('a', 'e', 'i', 'o', 'u');
zadatak 3.12
SELECT * FROM stud
WHERE
LEFT(ime Stud,1) NOT IN ('a', 'e', 'i', 'o','u')
OR
RIGHT(imeStud,1) NOT IN ('a', 'e', 'i', 'o', 'u');
zadatak 3.12
SELECT * FROM stud
WHERE
imeStus LIKE '%nk%'
OR
prezStud LIKE '%nk%';
zadatak 3.13.
SELECT * FROM stud
WHERE
LEFT(ime Stud,1)  IN ('a', 'e', 'i', 'o','u')
OR
RIGHT(imeStud,1)  IN ('a', 'e', 'i', 'o', 'u');
zadatak 3.14.
SELECT * FROM stud
WHERE
imeStus LIKE '%nk%'
OR
prezStud LIKE '%nk%';
zadatak 3.15
SELECT imeStud,prezStud,nazPred,ocjena
FROM ispit i 
JOIN stud s ON immbrStud=s.mbrStud
JOIN pred p ON p.sifPred=i.sifPred;
zadatak 3.16.
SELECT imeStud,prezStud,
m.nazMjesto AS 'Mjesto rođenja',
z.nazZupanija AS 'Zupanija rođenja',
m2.nazMjesto AS 'Mjesto Boravka'
z2.nazZupanja AS 'Zupanija boravka'
FROM stud s
JOIN mjesto m ON m.pbr=s.pbrRod
JOIN zupanija z ON z.sifZupanija=m.sifZupanija
JOIN mjesto m2 ON s.pbrStan=m2.pbr
JOIN zupanija z2 ON z2.sifZupanija=m2.sifZupanija;
zadatak 3.17.
SELECT nazPred, nazOrgjed, upisanoStud
FROM pred
JOIN orgjed ON pred.sifOrgjed=orgjed.sifOrgjed
WHERE upisanoStud>20;
zadatak 3.18.
SELECT DISTINCT nazMjesto
FROM mjesto
JOIN stud ON mjesto.pbr=stud.pbrStan;
3.19.
SELECT DISTINCT nazMjesto
FROM mjesto
JOIN stud ON mjesto.pbr=stud.pbrStan;
WHERE pbrStan=pbrRod;
zadatak 3.20.
SELECT nazPred, oznDvorana
FROM pred
LEFT JOIN rezervacija
ON pred.sifPred = rezervacija.sifPred
WHERE brojSatiTjedno>2;
zadatak 3.21.
SELECT nazPred, oznDvorana,nazOrgjed
FROM pred
JOIN rezervacija ON pred.sifPred=rezervacija.sifPred
JOIN orgjed ON orgjed.sifOrgjed=pred.sifOrgjed;
zadatak 3.22.
SELECT DISTINCT imeNastavnik,prezNastavnik
FROM nastavnik
JOIN ispit ON ispit.sifNastavnik=nastavnik.sifNastavnik
JOIN stud ON ispit.mbrStud=stud.mbrStud
JOIN mjesto m1 ON m1.pbr=stud.pbrStan
JOIN mjesto m2 ON m2.pbr=nastavnik.pbrStan
WHERE m1.sifZupanija=m2.sifZupanija;
zadatak 3.23.
SELECT imeStud, prezStud
FROM stud
JOIN mjesto m1 on stud.pbrrod=m1.pbr
JOIN mjesto m2 on stud.pbrstan=m2.pbr
WHERE stud.pbrrod<>stud.pbrstan
AND m1.sifzupanija=m2.sifzupanija;
zadatak 3.24.
SELECT stud.*, nastavnik.*
FROM stud,nastavnik
WHERE stud.prezStud=nastavnik.prezNastavnik;
zadatak 3.25.
SELECT DISTINCT imeStud,prezStud,nazMjesto
FROM stud
JOIN mjesto ON mjesto.pbr=stud.pbrStan
JOIN ispit ON stud.mbrStud=ispit.mbrStud
JOIN pred ON pred.sifPred=ispit.sifPred
WHERE nazPred='Osnove baza podataka' AND ocjena=1;
zadatak 3.26.
SELECT
imeNastavnik, prezNastavnik,
nazMjesto, nazZupanija, nazPred, ocjena
FROM nastavnik
JOIN mjesto
ON mjesto.pbr=nastavnik.pbrStan JOIN ispit
ON ispit.sifNastavnik=nastavnik.sifNastavnik
JOIN pred
ON pred.sifPred=ispit.sifPred
WHERE ocjena=2 OR ocjena=3
ORDER BY nazPred;

USE Upisi_polaznika;
UPDATE tecajevi
SET naziv_tecaja='Osnove obrade teksta - MS Word'
WHERE naziv tecaja='Microsoft Word';

zadatak 4.2.
USE Upisi_polaznika;
UPDATE upisi
SET sifra_tecaja='003'
WHERE sifra_polaznika=6;

zadatak 4.3.
USE Upisi_polaznika;
DELETE FROM upisi
WHERE sifra_tecaja='PO1';
USE fakultet;
CREATE TABLE PredmetiDvorane
SELECT oznDvorane, nazPred, sat FROM pred
JOIN rezervacija ON pred.sifPred=rezervacija.sifPred;

zadatak 4.5.
USE fakultet;
CREATE VIEW Stanovanje AS
SELECT imeNastavnik,prezNastavnik,nazMjesto
FROM nastavnik
JOIN mjesto ON nastavnik.pbrStan=mjesto.pbr

zadatak 4.6.
USE fakultet;
CREATE VIEW ProlaznostIspita AS
SELECT
imeStud,prezStud,nazPred,ocjena,
imeNastavnik,prezNastavnik
FROM stud
JOIN ispit
ON stud.mbrStud=ispit.mbrStud
JOIN nastavnik
ON nastavnik.sifNastavnik=ispit.sifNastavnik
JOIN pred
ON pred.sifPred=ispit.sifPred;

SELECT imeStud,prezStud,nazMjesto
FROM stud
JOIN mjesto ON mjesto.pbr=stud.pbrRod
WHERE LEFT(IMEsTUD,1)='F';

ZADATAK 2
SELECT imeNastavnik,prezNastavnik
FROM nastavnik
JOIN mjesto ON mjesto.pbr=nastavnik.pbrStan
WHERE SUBSTRING(nazMjesto,3)='Z';

ZADATAK 3
SELECT imeNastavnik,prezNastavnik
FROM stud
JOIN ispit ON ispit.mbr=stud.mbrStud
JOIN nastavnik ON ispit.sifNastavnik=nastavnik.sifNastavnik
WHERE SUBSTRING(imeStud,5,1)=SUBSTRING(imeNastavnik,5,1);

ZADATAK 4

SELECT nazZupanija FROM zupanija
WHERE LENGTH(nazZupanija) BETWEEN 13 AND 20;

ZADATAK 5

SELECT imeStud, prezStud FROM stud
WHERE DATE_FORMAT(datRodStud,%M)='May';

zadatak 6

SELECT DISTINCT imeStud,prezStud FROM stud
JOIN ispit ON stud.mbrStud=ispit.mbeStud
WHERE DAY(datIspit) BETWEEN 10 AND 20;

ZADATAK 7

SELECT imeNastavnik, prezNastavnik, m1.nazMjesto,
imeStud,preStud, m2.nazMjesto
FROM nastavnik
JOIN ispit ON ispit.sifNastavnik=nastavnik.sifNastavnik
JOIN mjesto m1 ON m1.pbr=nastavnik.pbrStan
JOIN stud ON stud.mbrStud=ispit.mbrStud
JOIN mjesto m2 ON M2.pbr=stud.pbrRod
WHERE MONTH(datIspit)=6 AND m1.nazMjesto=m2.nazMjesto;