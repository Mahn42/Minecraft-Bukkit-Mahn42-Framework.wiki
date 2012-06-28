# DBSet
DBSet bildet eine einfache Datenbanktabelle ab. Hier werden Datensätze als [[DBRecord]] abgelegt. Das DBSet wird in einer CSV Datei abgespeichert. Um ein DBSet zu nutzen sollte eine Ableitung von DBSet angelegt werden und auch von [[DBRecord]]. Die Ableitung von DBSet registriert die Ableitung von DBRecord als ihre Datensatzklasse.

***

    public class MyDBRecord extends DBRecord {
        public string myColumn = "";
    }
    public class MyDBSet extends DBSet {
        public MyDBSet(File aFile) {
            super(MyDBRecord.class, aFile);
        }
    }

***

Es gibt für spezielle Datentabellen vordefinierte Ableitungen von DBSet. [[DBWorldSet]] ist eine Datentabelle, welche von einer World abhängt.
