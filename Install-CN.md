# Install OAI-CN
A network 4G has HSS (Home Subscriber Server Entity), MME (Mobility Management Entity), SPGWC and SPGWU. 

<pre><code># Install the OAI CN
cd mosaic5g/
./build_m5g -C v2

#Check if it has been successfully installed by searching oai-hss, oai-mme,oai-spgwc, and oai-spgwu in the output:
snap list</code></pre>

# Configure HSS

<pre><code># we need to grant permissions:
sudo snap connect oai-hss:log-observe
sudo snap connect oai-hss:process-control
sudo snap connect oai-hss:network-control
sudo oai-hss.init</code></pre>

We're going to configure file `hss_rel14`, it is necesarry to verify if the `Identity` is matching `"<hostname>.openair5G.eur"`.
<pre><code>sudo gedit $(oai-hss.conf-get)</code></pre>

The `hss_rel14` file have the next information:


# Configure MME
<pre><code># we need to grant permissions:
sudo snap connect oai-mme:log-observe
sudo snap connect oai-mme:process-control
sudo snap connect oai-mme:network-control 
sudo oai-mme.init</code></pre>

We're going to configure file `mme.conf`, it is necesarry to verify `GUMMEI_LIST` and `TAI_LIST` to match your desired PLMN configuration in this case it was left by default with an MCC of 208 and an MNC of 95. Also, It must be verified that the `HSS_HOSTNAME` matches the hostname of the computer and the `NETWORK_INTERFACES` section, change the ip addresses to match your network configuration.
<pre><code>sudo gedit $(sudo oai-mme.conf-get)</code></pre>

The `mme.conf` file have the next information:

# Configure SPGWC and SPGWU
<pre><code># we need to grant permissions:
sudo snap connect oai-spgwc:log-observe
sudo snap connect oai-spgwc:process-control
sudo snap connect oai-spgwu:process-control 
sudo snap connect oai-spgwu:network-control 
sudo snap connect oai-spgwu:firewall-control 
sudo snap connect oai-spgwu:log-observe
sudo oai-spgwc.init
sudo oai-spgwu.init</code></pre>

We're going to configure file `spgwc.conf` and `spgwu.conf`, check the networking configuration in `INTERFACES`. Also, in the `spgwc.conf` file is necessary to change the DNS to that of your service provider, to know your DNS use the command `nmcli dev show | grep DNS`

<pre><code>sudo gedit $(sudo oai-spgwc.conf-get)
sudo gedit $(sudo oai-spgwu.conf-get)
</code></pre>

The `spgwc.conf` and `spgwu.conf` file have the next information:


