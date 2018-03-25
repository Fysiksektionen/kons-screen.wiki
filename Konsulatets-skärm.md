Detta är kod som utvecklats av F.dev för att styra skärmen som hänger i konsulatet.
Koden är skriven för att användas på en Raspberry Pi-en med stöd från servern som hemsidan ligger på för att uppdatera data.

==Installation==
Installationsguiden är skriven för dig som kör ett linux-baserat operativsystem.

===Installera med <code>setup.sh</code>===
Vi har skapat en installationsfil som heter <code>setup.sh</code>. För att installera programvaran extraherar du filerna på valfri plats och noterar sökvägen dit, <code>your-path</code>. Därefter öppnar du terminalen och navigerar till <code>~/your-path/kons-screen/</code> och kör följande kod:
<source lang="shell">
    ./setup.sh
</source>

===Manuell installation===
Följande instruktioner förutsätter att <code>python</code> är av version <code>python3.4+</code>.
Kolla din python-version med <code>python --version</code>. I vissa fall finner du <code>python3</code> genom

<source lang="shell">python3</source>
====Frontend====
Om du inte redan har <code>nodejs</code> eller <code>npm</code> så kör du
<code>
    sudo apt-get install nodejs
</code>
och därefter
<code>
    sudo apt-get install npm
</code>
För att sedan installera appen så går du in i <code>frontend/</code> och kör
<code>
    npm install
</code>
====Backend====
För att installera alla dependencies till <code>app.py</code> så kan du köra kommandot
<code>
    pip3 install -r requirements.txt
</code>
Om kommandot <code>pip3</code> inte känns igen så kör du samma kommando fast med <code>pip</code> istället.
Om detta mot all förmodan inte skulle fungera så måste du först installera pip med
<code>
    sudo apt-get install python-pip
</code>
eller
<code>
    sudo apt-get install python3-pip
</code>
==Användning==

===Frontend===
För att förhandsgranska <code>index.html</code> så måste du först köra <code>npm start</code> när du är i <code>frontend/</code>.
Efter detta så serveras appen på <code>localhost:3000</code>. För att data ska fyllas i så måste <code>app.py</code> köras,
se instruktioner nedan.

===Backend===
Det finns flera sätt att köra <code>app.py</code> på; du kan välja mellan att använda en lokal databas,
eller att koppla upp dig mot [[https://f.kth.se]] och använda data som uppdateras regelbundet.
För att använda en lokal databas så kör du kommandot <code>python app.py</code> och för att använda data
från [[https://f.kth.se]] så körs istället <code>python app.py --remotedb</code>.

Datan i <code>APIs/db/</code> är gammal så i vissa fall måste datan uppdateras manuellt för att den ska visas på frontend.

Ytterligare startalternativ till <code>app.py</code> är <code>--debug</code> som tillåter dig att spara ändringar och se dessa genom att bara uppdatera sidan istället för att behöva starta om <code>app.py</code>.

Exempelanvändning: <code>python app.py --debug --remotedb</code>.
