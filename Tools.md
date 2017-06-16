# CONTENT
1. [Gollum](#gollum-install)
1. [SS](#shadowsocks)

# GOLLUM INSTALL

### OSX 10.11.x
    brew install icu4c
    gem install charlock_holmes -- --with-icu-dir=/usr/local/opt/icu4c
    gem install gollum
    sudo gem install nokogiri -v '1.6.6.2' -- --use-system-libraries --with-xml2-include=/usr/include/libxml2 --    with-xml2-lib=/usr/lib

+ For OSX 10.11.x nokogiri may need install lixml2.`brew install lixml2`

    * Lib lixml2 path rechange to `--with-xml2-include=/usr/local/Cellar/libxml2/[version]/include`

+ For local Chinese support 
    * Install gollum-rugged_adapte. `sudo gem install gollum-rugged_adapter`
    * start gollum with command `gollum --adapter rugged `

### Windows

> Coming soon


###### [Official Doc](https://github.com/gollum/gollum/wiki/Installation)






    

