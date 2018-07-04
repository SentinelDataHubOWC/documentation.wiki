Collection of temporary script without a location
=================================================


# Flags
## flags for english, italian, spanish


```
<img on-click="onLangIta" src="http://icons.iconarchive.com/icons/wikipedia/flags/256/IT-Italy-Flag-icon.png" alt="english" height="42">
<img on-click="onLangEng" src="http://icons.iconarchive.com/icons/wikipedia/flags/256/GB-United-Kingdom-Flag-icon.png" alt="english" height="42">
<img on-click="onLangSpa" src="http://icons.iconarchive.com/icons/wikipedia/flags/256/ES-Spain-Flag-icon.png" alt="english" height="42" width="42"> 



            onLangEng() {
                this.TranslateComponent('en');

            }

            onLangIta() {
                this.TranslateComponent('it');

            }

            onLangSpa() {
                this.TranslateComponent('es');
            }


            TranslateComponent(lan) {
                this.componentLanguage = lan;
                this.OnReadyTranslateValues();
            }

                <!-- Logout Button -->
                <paper-button class="log-button" raised on-click="tryLogout">{{logout}}</paper-button>


```