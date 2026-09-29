TS ERDDAP Data Download Troubleshooting

Check the ERDDAP and Tomcat logs at the following locations:
/home/coriolix/erddap/logs/
/var/log/supervisor/tomcat*
/usr/share/tomcat/logs/

ERDDAP_URL="https://coriolix.sikuliaq.alaska.edu/erddap"
SEARCH_TERM="11017"

wget --no-check-certificate -O /tmp/erddap.out $ERDDAP_URL/index.html

cat /tmp/erddap.out | grep View

wget --no-check-certificate -O /tmp/erddap_list.out  $ERDDAP_URL/info/index.html

cat /tmp/erddap_list.out | grep $SEARCH_TERM

wget --no-check-certificate -O /tmp/erddap_all.out  $ERDDAP_URL/info/allDatasets/index.html

includes info about datasets that failed to load
wget --no-check-certificate -O /tmp/erddap_status.out https://coriolix.sikuliaq.alaska.edu/erddap/status.html

cat /tmp/erddap_status.out | grep "Failed To Load"
cat /tmp/erddap_status.out | grep $SEARCH_TERM

visually inspect the datasets.xml file.  Did all datasets that failed happen together at the end of the file?  
If so there may be an issue with a typo/character in the first item in the set.

check the table exists and has the correct permissions

psql -h localhost -U coriolix_admin -d pub_sikuliaq
\dp

