#1. First, we went over the best homework and did a quiz about what we learned from last class.
 2. We looked at the COVID-19 [data](https://github.com/CSSEGISandData/COVID-19/blob/master/csse_covid_19_data/csse_covid_19_daily_reports/06-15-2020.csv) from Johns Hopkins University. We can turn the data into their original form by pressing the "Raw" button on the website.
 3. csv = comma separated values and json = javascript object notation
 4. We also created a new file on IDLE and it's used to transform the csv to json.
Below is a detailed explanation of the code "csv2json":

'''

fileobj = open("test.csv", "r") #This means it tells the laptop to open the file "test.csv" and read it.
datalist = fileobj.readlines #This will automatically make the laptop to read all of the lines of "test.csv" except for the first line.
fileobj.close()#close the file
#print datalist(We can comment this line out since it's only used to test the code above when we first wrote them)

conflist = []#To create an empty list of people who were confirmed with COVID-19
for country in datalist:
    #print(country)#Again, this is commented because it's only used for testing
    templist = country.split(",")
    pname = templist[2]#We always count index from 0, and province is at the second index after the comma.
    cname = templist[3]#Country name is after the third comma
    lat = templist[5]#Latitude is after the fifth comma
    lon = templist[6]#Longitude is after the sixth comma.
    conf = int(templist[7])#The number of confirmed people are after the seventh comma, and they have to be integers.
    conflist.append({"pname" = pname, "cname" = cnmae, "lat" = lat, "lon" = lon, "conf" = conf})#append means to add something into the list.
    fileout = open("test.js", "w")#open test.js, and command it to write
    fileout.write("data=" + str(conflist))#write "data=" and the number form of conflist
    fileout.close()#close the file

'''