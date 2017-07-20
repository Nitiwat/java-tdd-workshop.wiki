Welcome to the java-tdd-workshop wiki!
### Run java ผ่าน cmd
* javac -version => not recognized  > > > > > > > > > > > > > > > > > > > ยังไม่ได้set JAVA HOME
* set JAVA_HOME = C:\Program Files\Java\jdk1.8.0_131> > > > > > > > > > > ที่อยู่JAVA HOMEแต่ละเครื่อง
* set PATH=.;%JAVA_HOME%\bin;%PATH%
* javac -version => javac 1.8.0_131
* javac -d Classes1 Hello.java  > > > > > > > > > > > > > > > > > > > > > >สร้างClasses1ไว้เก็บไฟล์.Class
* set CLASSPATH =.;C:\Users\nitiwat.n\Desktop\classes1;%CLASSPATH%  > > >บอกตำแหน่งที่เก็บไฟล์.Class
* java demo.Hello  > > > > > > > > > > > > > > > > > > > > > > > > > > > รันdemo.Hello
## คำสั่งcmd
* dir   > > > > > > > > >  ดูว่ามีไฟล์อะไรบ้าง
* mkdir (ชื่อโฟลเดอร์)> >สร้างโฟลเดอร์
* cd (ชื่อโฟล์เดอร์)> > > เข้าโฟลเดอร์
* cd ..  > > > > > > > > > ย้อนไปโฟลเดอร์ก่อนหน้า
### Git(download and commit)
* click green button => copy to clipboard
* git clone (url)  > > > > > > > > > > > > > > > > > Open(IntelliJ)=>java-tdd-workshop=>projectName
* git status => git add . => git status > > > > > > > แดง => เพิ่ม => เขียว
* git commit -m "Edit case1:gogogogoogo"
* git push origin master