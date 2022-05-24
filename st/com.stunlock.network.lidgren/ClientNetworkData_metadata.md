Type: Stunlock.Network.Lidgren.ClientNetworkData:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: _NextStatsUpdate
		Type: System.Double
		Offset in Defining Type: 0x0
		Has Default: False

	Field: LastSecondSentBytes
		Type: System.Int64
		Offset in Defining Type: 0x8
		Has Default: False

	Field: LastSecondReceivedBytes
		Type: System.Int64
		Offset in Defining Type: 0x10
		Has Default: False

	Field: LastSecondSentPackets
		Type: System.Int64
		Offset in Defining Type: 0x18
		Has Default: False

	Field: LastSecondReceivedPackets
		Type: System.Int64
		Offset in Defining Type: 0x20
		Has Default: False

	Field: LastSecondSentMessages
		Type: System.Int64
		Offset in Defining Type: 0x28
		Has Default: False

	Field: LastSecondReceivedMessages
		Type: System.Int64
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _TotalSentMessages
		Type: System.Int32
		Offset in Defining Type: 0x38
		Has Default: False

	Field: _TotalReceivedMessages
		Type: System.Int32
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: _TempMaxBytesReceivedPerSecond
		Type: System.Int32
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _TempMaxBytesSentPerSecond
		Type: System.Int32
		Offset in Defining Type: 0x44
		Has Default: False

	Field: Stats
		Type: Stunlock.Network.ClientTransportStats
		Offset in Defining Type: 0x48
		Has Default: False

	Method: Update:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04574990
		Ram Offset 0x184575590
		Virtual Method Slot: 65535

		Parameter 0:
			Name: timeNow
			Type: System.Double
			Default Value: 
		Parameter 1:
			Name: latency
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: serverIP
			Type: System.String
			Default Value: 
		Parameter 3:
			Name: sentBytes
			Type: System.Int64
			Default Value: 
		Parameter 4:
			Name: receivedBytes
			Type: System.Int64
			Default Value: 
		Parameter 5:
			Name: sentPackets
			Type: System.Int64
			Default Value: 
		Parameter 6:
			Name: receivedPackets
			Type: System.Int64
			Default Value: 
	Method: UpdatePerSecond:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04574910
		Ram Offset 0x184575510
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sentBytes
			Type: System.Int64
			Default Value: 
		Parameter 1:
			Name: receivedBytes
			Type: System.Int64
			Default Value: 
		Parameter 2:
			Name: sentPackets
			Type: System.Int64
			Default Value: 
		Parameter 3:
			Name: receivedPackets
			Type: System.Int64
			Default Value: 
	Method: SentMessage:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04574900
		Ram Offset 0x184575500
		Virtual Method Slot: 65535

		Parameter 0:
			Name: lengthBytes
			Type: System.Int32
			Default Value: 
	Method: ReceivedMessage:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x045748F0
		Ram Offset 0x1845754f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: lengthBytes
			Type: System.Int32
			Default Value: 