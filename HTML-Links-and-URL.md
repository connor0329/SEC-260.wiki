# Lab

### **Creating new directories**

* Start within the root directory of the web server, "cd /var/www/html"

**About**

* mkdir about

**Locations**

* mkdir locations

**Montreal, Detroit, Burlington, Berlin**

* mkdir locations/montreal
* mkdir locations/detroit
* mkdir locations/burlington
* mkdir locations/berlin

**Specials**

* mkdir specials

### **Creating Simple HTML pages (index.html) for each directory**

EX:

* Go to the about directory, "cd /var/www/html/about"
* Type "sudo vi index.html"
* Fill out like this:

![image](https://github.com/user-attachments/assets/bf1daa2c-4dd3-41b0-87ce-9664213c7783)

### **Adding relative links in the HTML (/var/www/html) directory**

* Go to the home directory for HTML, "cd /var/www/html"
* Open the index.html file, "sudo vi index.html"
* Add relative links for the directories within the "html" directory (about, locations, and specials)
* Should look like this:

![image](https://github.com/user-attachments/assets/b69dade8-52f4-470a-9ac0-50939e97f35a)

* Do this for each directory (locations, about, and specials) as well as the areas within locations (burlington, berlin, detroit, montreal)


### **Adding a absolute link in the HTML (/var/www/html) directory**

* Go to the home directory for HTML, "cd /var/www/html"
* Open the index.html file, "sudo vi index.html"
* Add an absolute link to the Burlington directory's "index.html" file
* Should look like this

![image](https://github.com/user-attachments/assets/7ce3ab21-e0d2-4d48-a4e4-ce040310d01c)


