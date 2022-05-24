Type: ServerStatisticsTracker


	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.ServerStatisticsTracker
	System.Void Update(System.Double timeNow, System.Boolean& tickPerSecond)
		tickPerSecond.m_value = 

		if ( != 0)
		    System.Int32 _TotalSentMessages = this._TotalSentMessages
		    this.Stats.MessagesSentPerSecond = _TotalSentMessages
		    System.Int32 _TotalReceivedMessages = this._TotalReceivedMessages
		    this.Stats.MessagesReceivedPerSecond = _TotalReceivedMessages
		    ulong local5 = 0
		    System.Int32 _TotalSentMessages2 = this._TotalSentMessages
		    this.LastSecondSentMessages = _TotalSentMessages2
		    System.Int32 _TotalReceivedMessages2 = this._TotalReceivedMessages
		    this.LastSecondReceivedMessages = _TotalReceivedMessages2
		    System.Int32 _TempMaxBytesSentPerSecond = this._TempMaxBytesSentPerSecond
		    this.Stats.MessagesMaxBytesSentPerSecond = _TempMaxBytesSentPerSecond
		    System.Int32 _TempMaxBytesReceivedPerSecond = this._TempMaxBytesReceivedPerSecond
		    this._TempMaxBytesSentPerSecond = local5
		    this.Stats.MessagesMaxBytesReceivedPerSecond = _TempMaxBytesReceivedPerSecond
		    this._TempMaxBytesReceivedPerSecond = local5
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.ServerStatisticsTracker
	System.Void UpdatePerSecond()
		System.Int32 _TotalSentMessages = this._TotalSentMessages
		ulong local2 = 0
		this.Stats.MessagesSentPerSecond = _TotalSentMessages
		System.Int32 _TotalReceivedMessages = this._TotalReceivedMessages
		this.Stats.MessagesReceivedPerSecond = _TotalReceivedMessages
		System.Int32 _TotalSentMessages2 = this._TotalSentMessages
		this.LastSecondSentMessages = _TotalSentMessages2
		System.Int32 _TotalReceivedMessages2 = this._TotalReceivedMessages
		this.LastSecondReceivedMessages = _TotalReceivedMessages2
		System.Int32 _TempMaxBytesSentPerSecond = this._TempMaxBytesSentPerSecond
		this.Stats.MessagesMaxBytesSentPerSecond = _TempMaxBytesSentPerSecond
		System.Int32 _TempMaxBytesReceivedPerSecond = this._TempMaxBytesReceivedPerSecond
		this._TempMaxBytesSentPerSecond = local2
		this.Stats.MessagesMaxBytesReceivedPerSecond = _TempMaxBytesReceivedPerSecond
		this._TempMaxBytesReceivedPerSecond = local2
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.ServerStatisticsTracker
	System.Void SetPerSecondStats(System.Int32 bytesSentPerSecond, System.Int32 bytesReceivedPerSecond, System.Int32 packetsSentPerSecond, System.Int32 packetsReceivedPerSecond)
		this.Stats.BytesSentPerSecond = bytesSentPerSecond
		this.Stats.BytesReceivedPerSecond = bytesReceivedPerSecond
		this.Stats.PacketsSentPerSecond = packetsSentPerSecond
		this.Stats.PacketsReceivedPerSecond = 0
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.ServerStatisticsTracker
	System.Void SentMessage(System.Int32 lengthBytes)

		if (lengthBytes > this._TempMaxBytesSentPerSecond)
		    this._TempMaxBytesSentPerSecond = lengthBytes
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Steam.ServerStatisticsTracker
	System.Void ReceivedMessage(System.Int32 lengthBytes)

		if (lengthBytes > this._TempMaxBytesReceivedPerSecond)
		    this._TempMaxBytesReceivedPerSecond = lengthBytes
		endif
        
		return


