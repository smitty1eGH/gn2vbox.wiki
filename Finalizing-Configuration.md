# Locale, TZ

`echo 'en_US ISO-8859-1'   > /etc/locale.gen`

`echo 'en_US.UTF-8 UTF-8' >> /etc/locale.gen`

`echo "America/New_York" > /etc/timezone`

`emerge --config sys-libs/timezone-data`

***
