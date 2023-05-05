## Description
Software-Defined Networking (SDN). It is an approach to networking in which the control and forwarding functions of the network are decoupled, In traditional networking, these functions are typically combined into a single device, such as a router or switch. However, with SDN, the control function is separated from the forwarding function, and the network is controlled by a software-based controller. This allows for greater flexibility and programmability in the network, making it easier to manage and optimize for specific use cases.


# Drone
The drone application is a web server that can show the status of the RAN graphically in a web browser.
```python
cd mosaic5g/store/sdk/frontend/drone/
python drone.py --port=8088 --address=127.0.0.1
```

After running the `drone`, we go to our browser and type localhost:8088.