This page contains test scenarios for developers and those testing new versions. The idea is to have a GEDCOM that can be used for testing all different scenarios. As we need new scenarios for testing GVExport, the scenarios should be added here, and the GEDCOM should be updated if current records don't provide the required scenario.

This page is still in development, but the end result should have:
- A table of scenarios and details of the records that fulfill the scenario.
- A GEDCOM that can be loaded into a blank tree in webtrees for use in testing.
- Every individual should have a different first name - no double ups

# Scenarios

Scenario ID | Description                    | Records fulfilling scenario
------------|-----------------------------------|----------------------------
1           | Individual with mother            | Individual Jane (X40) is the mother of Matthew (X42)
2           | Individual with father            | Individual Joe (X1) is the father of Matthew (X42)
3           | Individual with brother           | Individual Liam (X53) is the brother of Matthew (X42)
4           | Individual with sister            | Individual Olivia (X54) is the sister of Matthew (X42)
5           | Male with female spouse           | Individual Mary (X43) is the wife of Matthew (X42)
6           | Female with male spouse           | Individual Matthew (X42) is the husband of Mary (X43)
7           | Ex-spouse of spouse               | Individual XX is the husband of XX who has ex-wife XX
8           | Father of ex-spouse of spouse     | Individual XX is the father of XX in scenario 7
9           | Adopted child                     | Individual Susan (X45) was adopted by Matthew (X42) and Mary (X43)
10          | Foster child                      | Individual Tony (X52) is the foster child of Matthew (X42) and Mary (X43)
11          | Sealing child                     | Individual Maria (X55) is the sealing child of Matthew (X42) and Mary (X43)
12          | Birth child                       | Individual  Alice (X57) is the birth child of Matthew (X42) and Mary (X43)
13          | Radāʿ child                       | Individual Dylan (X56) is the Radāʿ child of Matthew (X42) and Mary (X43)
14          | Child with no pedigree set        | Individual Martin (X58) is the child of Matthew (X42) and Mary (X43)
15          | Second name in another script     | 

# GEDCOM

Copy the below into a text file using notepad or your favourite text editor, and save as "gvexporttext.ged".

Create a new tree from the control panel in webtrees, and then click on the new tree. Choose the option to Import, and select the file you have created. This tree now has the test data in it.

````
0 HEAD
1 SOUR webtrees
2 NAME webtrees
2 VERS 2.1.7
1 DEST DISKETTE
1 DATE 22 AUG 2022
2 TIME 23:35:31
1 GEDC
2 VERS 5.5.1
2 FORM LINEAGE-LINKED
1 CHAR UTF-8
1 FILE gvetest.ged
0 @X1@ INDI
1 NAME Joe /BLOGGS/
1 SEX M
1 BIRT
2 DATE 01 JAN 1850
1 FAMS @X41@
0 @X40@ INDI
1 SEX F
1 NAME Jane /Smith/
2 TYPE BIRTH
2 GIVN Jane
2 SURN Smith
1 NAME /BLOGGS/
2 TYPE MARRIED
2 SURN BLOGGS
1 CHAN
2 DATE 13 AUG 2022
3 TIME 21:27:53
1 FAMS @X41@
0 @X42@ INDI
1 FAMC @X41@
1 SEX M
1 NAME Matthew /BLOGGS/
2 TYPE BIRTH
2 GIVN Matthew
2 SURN BLOGGS
1 CHAN
2 DATE 13 AUG 2022
3 TIME 21:28:09
1 FAMS @X44@
0 @X43@ INDI
1 SEX F
1 NAME Mary /Black/
2 TYPE BIRTH
2 GIVN Mary
2 SURN Black
1 NAME /BLOGGS/
2 TYPE MARRIED
2 SURN BLOGGS
1 CHAN
2 DATE 13 AUG 2022
3 TIME 21:30:53
1 FAMS @X44@
1 FAMC @X47@
0 @X45@ INDI
1 SEX F
1 NAME Susan /BLOGGS/
2 TYPE ADOPTED
2 GIVN Susan
2 SURN BLOGGS
1 CHAN
2 DATE 13 AUG 2022
3 TIME 21:36:51
1 FAMC @X44@
2 PEDI ADOPTED
1 ADOP
2 FAMC @X44@
3 ADOP BOTH
1 NAME Susan /Brown/
2 TYPE BIRTH
2 GIVN Susan
2 SURN Brown
0 @X46@ INDI
1 SEX M
1 NAME Joseph /Black/
2 TYPE BIRTH
2 GIVN Joseph
2 SURN Black
1 CHAN
2 DATE 13 AUG 2022
3 TIME 21:38:05
1 FAMS @X47@
0 @X48@ INDI
1 FAMS @X47@
1 SEX F
1 NAME Constance /Blackadder/
2 TYPE BIRTH
2 GIVN Constance
2 SURN Blackadder
1 NAME /Black/
2 TYPE MARRIED
2 SURN Black
1 CHAN
2 DATE 13 AUG 2022
3 TIME 21:38:43
0 @X52@ INDI
1 SEX M
1 NAME Tony /Jones/
2 TYPE BIRTH
2 GIVN Tony
2 SURN Jones
1 CHAN
2 DATE 22 AUG 2022
3 TIME 04:25:37
1 FAMC @X44@
2 PEDI FOSTER
1 EVEN
2 TYPE FOSTER
0 @X53@ INDI
1 FAMC @X41@
1 SEX M
1 NAME Liam /BLOGGS/
2 TYPE BIRTH
2 GIVN Liam
2 SURN BLOGGS
1 CHAN
2 DATE 22 AUG 2022
3 TIME 21:46:41
0 @X54@ INDI
1 FAMC @X41@
1 SEX F
1 NAME Olivia /BLOGGS/
2 TYPE BIRTH
2 GIVN Olivia
2 SURN BLOGGS
1 CHAN
2 DATE 22 AUG 2022
3 TIME 21:47:48
0 @X55@ INDI
1 SEX F
1 NAME Maria /Young/
2 TYPE BIRTH
2 GIVN Maria
2 SURN Young
1 CHAN
2 DATE 22 AUG 2022
3 TIME 22:07:08
1 FAMC @X44@
2 PEDI SEALING
1 SLGC
2 FAMC @X44@
0 @X56@ INDI
1 SEX M
1 NAME Dylan /King/
2 TYPE BIRTH
2 GIVN Dylan
2 SURN King
1 CHAN
2 DATE 22 AUG 2022
3 TIME 23:24:01
1 FAMC @X44@
2 PEDI RADA
0 @X57@ INDI
1 FAMC @X44@
1 SEX F
1 NAME Alice /BLOGGS/
2 TYPE BIRTH
2 GIVN Alice
2 SURN BLOGGS
1 CHAN
2 DATE 22 AUG 2022
3 TIME 23:30:40
0 @X58@ INDI
1 SEX M
1 NAME Martin /BLOGGS/
2 TYPE BIRTH
2 GIVN Martin
2 SURN BLOGGS
1 CHAN
2 DATE 22 AUG 2022
3 TIME 23:32:34
1 FAMC @X44@
0 @X41@ FAM
1 HUSB @X1@
1 WIFE @X40@
1 CHAN
2 DATE 13 AUG 2022
3 TIME 21:27:53
1 CHIL @X42@
1 CHIL @X53@
1 CHIL @X54@
0 @X44@ FAM
1 HUSB @X42@
1 WIFE @X43@
1 CHIL @X45@
1 CHIL @X52@
1 CHIL @X55@
1 CHIL @X56@
1 CHIL @X57@
1 CHAN
2 DATE 22 AUG 2022
3 TIME 23:32:34
1 CHIL @X58@
0 @X47@ FAM
1 CHIL @X43@
1 HUSB @X46@
1 CHAN
2 DATE 13 AUG 2022
3 TIME 21:38:05
1 WIFE @X48@
0 TRLR
````