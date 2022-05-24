Type: ServerNetworkData


	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Lidgren.ServerNetworkData
	System.Void Update(System.Double timeNow, System.Int64 sentBytes, System.Int64 receivedBytes, System.Int64 sentPackets, System.Int64 receivedPackets)
		this.Stats.BytesSentPerSecond = sentBytes
		sentBytes = receivedBytes
		this.Stats.BytesReceivedPerSecond = sentBytes
		this.Stats.PacketsSentPerSecond = 0
		this.Stats.PacketsReceivedPerSecond = 0
		System.Int32 _TotalSentMessages = this._TotalSentMessages
		this.Stats.MessagesSentPerSecond = _TotalSentMessages
		System.Int32 _TotalReceivedMessages = this._TotalReceivedMessages
		this.Stats.MessagesReceivedPerSecond = _TotalReceivedMessages
		System.Int32 _TotalSentMessages2 = this._TotalSentMessages
		this.LastSecondSentMessages = _TotalSentMessages2
		System.Int32 _TotalReceivedMessages2 = this._TotalReceivedMessages
		this.LastSecondReceivedMessages = _TotalReceivedMessages2
		System.Int32 _TempMaxBytesSentPerSecond = this._TempMaxBytesSentPerSecond
		this.LastSecondReceivedPackets = 0
		ulong local11 = 0
		this.LastSecondSentBytes = sentBytes
		this.LastSecondReceivedBytes = receivedBytes
		this.LastSecondSentPackets = 0
		this.Stats.MessagesMaxBytesSentPerSecond = _TempMaxBytesSentPerSecond
		System.Int32 _TempMaxBytesReceivedPerSecond = this._TempMaxBytesReceivedPerSecond
		this._TempMaxBytesSentPerSecond = local11
		this.Stats.MessagesMaxBytesReceivedPerSecond = _TempMaxBytesReceivedPerSecond
		this._TempMaxBytesReceivedPerSecond = local11
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Lidgren.ServerNetworkData
	System.Void UpdatePerSecond(System.Int64 sentBytes, System.Int64 receivedBytes, System.Int64 sentPackets, System.Int64 receivedPackets)
		this.Stats.BytesSentPerSecond = sentBytes
		sentBytes = receivedBytes
		this.Stats.BytesReceivedPerSecond = sentBytes
		sentBytes = sentPackets
		this.Stats.PacketsSentPerSecond = sentBytes
		this.Stats.PacketsReceivedPerSecond = 0
		System.Int32 _TotalSentMessages = this._TotalSentMessages
		this.Stats.MessagesSentPerSecond = _TotalSentMessages
		System.Int32 _TotalReceivedMessages = this._TotalReceivedMessages
		this.Stats.MessagesReceivedPerSecond = _TotalReceivedMessages
		System.Int32 _TotalSentMessages2 = this._TotalSentMessages
		this.LastSecondSentMessages = _TotalSentMessages2
		System.Int32 _TotalReceivedMessages2 = this._TotalReceivedMessages
		this.LastSecondReceivedMessages = _TotalReceivedMessages2
		System.Int32 _TempMaxBytesSentPerSecond = this._TempMaxBytesSentPerSecond
		this.LastSecondReceivedPackets = 0
		ulong local10 = 0
		this.LastSecondSentBytes = sentBytes
		this.LastSecondReceivedBytes = receivedBytes
		this.LastSecondSentPackets = sentPackets
		this.Stats.MessagesMaxBytesSentPerSecond = _TempMaxBytesSentPerSecond
		System.Int32 _TempMaxBytesReceivedPerSecond = this._TempMaxBytesReceivedPerSecond
		this._TempMaxBytesSentPerSecond = local10
		this.Stats.MessagesMaxBytesReceivedPerSecond = _TempMaxBytesReceivedPerSecond
		this._TempMaxBytesReceivedPerSecond = local10
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Lidgren.ServerNetworkData
	System.Void SentMessage(System.Int32 lengthBytes)

		if (lengthBytes > this._TempMaxBytesSentPerSecond)
		    this._TempMaxBytesSentPerSecond = lengthBytes
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: Stunlock.Network.Lidgren.ServerNetworkData
	System.Void ReceivedMessage(System.Int32 lengthBytes)

		if (lengthBytes > this._TempMaxBytesReceivedPerSecond)
		    this._TempMaxBytesReceivedPerSecond = lengthBytes
		endif
        
		return


