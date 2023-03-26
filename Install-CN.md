# Install OAI-CN
A network 4G has HSS (Home Subscriber Server Entity), MME (Mobility Management Entity), SPGWC and SPGWU. 

<pre><code># Install the OAI CN
cd mosaic5g/
./build_m5g -C v2

#Check if it has been successfully installed by searching oai-hss, oai-mme,oai-spgwc, and oai-spgwu in the output:
snap list</code></pre>

# Install HSS

<pre><code># we need to grant permissions:
sudo snap connect oai-hss:log-observe
sudo snap connect oai-hss:process-control
sudo snap connect oai-hss:network-control
sudo oai-hss.init   # Start OAI-HSS.
</code></pre>

We're going to configure file HSS, it is necesarry to verifycheck if the `Identity` is matching `"<hostname>.openair5G.eur"`
<pre><code>sudo gedit $(oai-hss.conf-get)</code></pre>

The `hss_rel14` file have the next information:






