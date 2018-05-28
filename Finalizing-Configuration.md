# Locale, TZ

`echo 'en_US ISO-8859-1'   > /etc/locale.gen`

`echo 'en_US.UTF-8 UTF-8' >> /etc/locale.gen`

`locale -a`

`eselect locale set 241 && . /etc/profile`

`echo "America/New_York" > /etc/timezone`

`emerge --config sys-libs/timezone-data`

***
