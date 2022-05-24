Type: NetUPnP


	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetUPnP
	System.Void .ctor(Lidgren.Network.NetPeer peer)
		this.m_serviceName = ""
		System.Threading.ManualResetEvent manualResetEvent = new System.Threading.ManualResetEvent()
		ulong local4 = 0

		manualResetEvent..ctor(local4) //(Boolean initialState)
		this.m_discoveryComplete = manualResetEvent

		base..ctor()
		this.m_peer = peer
		this.m_discoveryResponseDeadline = 0xFFEFFFFFFFFFFFFF
		return



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetUPnP
	System.Void Discover(Lidgren.Network.NetPeer peer)
		ulong local2 = 0

		System.Double now = Lidgren.Network.NetTime.Now
		ulong local4 = 0
		ulong local5 = 0
		this.m_status = local4

		System.Text.Encoding uTF8 = System.Text.Encoding.UTF8

		System.Byte[] bytes = uTF8.GetBytes("M-SEARCH * HTTP/1.1
        HOST: 239.255.255.250:1900
        ST:upnp:rootdevice
        MAN:"ssdp:discover"
        MX:3
        
        ") //(String s)
		System.Net.Sockets.Socket m_socket = peer.m_socket
		System.Int32 32 = 32

		m_socket.SetSocketOption(0xFFFF, 32, True) //(SocketOptionLevel optionLevel, SocketOptionName optionName, Boolean optionValue)
		ulong local9 = 0

		System.Net.IPAddress broadcastAddress = Lidgren.Network.NetUtility.GetBroadcastAddress()
		System.Net.IPEndPoint iPEndPoint = new System.Net.IPEndPoint()

		iPEndPoint..ctor(broadcastAddress, 0x76C) //(IPAddress address, Int32 port)
		System.Int32 length = bytes.Length
		ulong local14 = 0

		peer.RawSend(bytes, local14, length, iPEndPoint) //(Byte[] arr, Int32 offset, Int32 length, IPEndPoint destination)
		System.Net.Sockets.Socket m_socket2 = peer.m_socket
		ulong local16 = 0
		System.Int32 32 = 32

		m_socket2.SetSocketOption(0xFFFF, 32, local16) //(SocketOptionLevel optionLevel, SocketOptionName optionName, Boolean optionValue)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetUPnP
	System.Void CheckForDiscoveryTimeout()

		if (this.m_status == 0)
		    ulong local1 = 0

		    System.Double now = Lidgren.Network.NetTime.Now
		    this.m_status = 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetUPnP
	System.Void ExtractServiceUrl(System.String resp)
		ulong local3 = 0
		System.Xml.XmlDocument xmlDocument = new System.Xml.XmlDocument()

		xmlDocument..ctor()

		System.Net.WebRequest webRequest = System.Net.WebRequest.Create(resp) //(String requestUriString)

		System.Net.WebResponse response = webRequest.GetResponse()

		System.IO.Stream responseStream = response.GetResponseStream()

		xmlDocument.Load(responseStream) //(Stream inStream)

		if (response != 0)
		endif
        

		if (constant31 != 0)
            goto INSN_1845816B6
        endif

		System.Xml.XmlNameTable nameTable = xmlDocument.NameTable
		System.Xml.XmlNamespaceManager xmlNamespaceManager = new System.Xml.XmlNamespaceManager()

		xmlNamespaceManager..ctor(nameTable) //(XmlNameTable nameTable)

		xmlNamespaceManager.AddNamespace("tns", "urn:schemas-upnp-org:device-1-0") //(String prefix, String uri)

		System.Xml.XmlNode xmlNode = xmlDocument.SelectSingleNode("//tns:device/tns:deviceType/text()", xmlNamespaceManager) //(String xpath, XmlNamespaceManager nsmgr)

		System.String value = xmlNode.Value

		System.Boolean boolean = value.Contains("InternetGatewayDevice") //(String value)

		if (boolean == False)
            goto INSN_18458169C
        endif

		System.String string = System.String.Concat("//tns:service[tns:serviceType="urn:schemas-upnp-org:service:", "WANIPConnection", ":1"]/tns:controlURL/text()") //(String str0, String str1, String str2)

		System.Xml.XmlNode xmlNode2 = xmlDocument.SelectSingleNode(string, xmlNamespaceManager) //(String xpath, XmlNamespaceManager nsmgr)

		if (xmlNode2 != 0)
            goto INSN_18458156A
        endif

		System.String string2 = System.String.Concat("//tns:service[tns:serviceType="urn:schemas-upnp-org:service:", "WANPPPConnection", ":1"]/tns:controlURL/text()") //(String str0, String str1, String str2)

		System.Xml.XmlNode xmlNode3 = xmlDocument.SelectSingleNode(string2, xmlNamespaceManager) //(String xpath, XmlNamespaceManager nsmgr)

		if (xmlNode3 != 0)
            goto INSN_18458156A
        endif

		INSN_18458156A:

		System.String value2 = xmlNode3.Value

		System.Boolean boolean2 = value2.Contains("http:") //(String value)

		if (boolean2 != False)
            goto INSN_184581672
        endif

		System.Boolean boolean3 = value2.Contains(".") //(String value)

		if (boolean3 != False)
            goto INSN_184581672
        endif

		System.String string3 = .Replace("http://", "") //(String oldValue, String newValue)

		System.Int32 int32 = string3.IndexOf("/") //(String value)

		if (int32 == -1)
            goto INSN_18458165A
        endif
		ulong local38 = 0

		System.String string4 = string3.Substring(local38, int32) //(Int32 startIndex, Int32 length)

		INSN_18458165A:

		System.String string5 = System.String.Concat("http://", string4, value2) //(String str0, String str1, String str2)

		INSN_184581672:
		. = 2

		System.Boolean boolean4 = .Set()

		INSN_18458169C:
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1845816B6:
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Lidgren.Network.NetUPnP
	static System.String CombineUrls(System.String gatewayURL, System.String subURL)

		System.Boolean boolean = subURL.Contains("http:") //(String value)

		if (boolean == False)

		    System.Boolean boolean2 = subURL.Contains(".") //(String value)

		    if (boolean2 == False)

		        System.String string = gatewayURL.Replace("http://", "") //(String oldValue, String newValue)

		        System.Int32 int32 = string.IndexOf("/") //(String value)

		        if (int32 != -1)
		            ulong local11 = 0

		            System.String string2 = string.Substring(local11, int32) //(Int32 startIndex, Int32 length)
		        endif
                

		        System.String string3 = System.String.Concat("http://", string, subURL) //(String str0, String str1, String str2)
		        return string3
		    endif
            
		    return subURL
		    throw new System.NullReferenceException()


