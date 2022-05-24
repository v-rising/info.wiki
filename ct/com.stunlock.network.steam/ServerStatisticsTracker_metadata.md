Type: Stunlock.Network.Steam.ServerStatisticsTracker:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: _NextStatsUpdate
		Type: System.Double
		Offset in Defining Type: 0x0
		Has Default: False

	Field: LastSecondSentMessages
		Type: System.Int64
		Offset in Defining Type: 0x8
		Has Default: False

	Field: LastSecondReceivedMessages
		Type: System.Int64
		Offset in Defining Type: 0x10
		Has Default: False

	Field: _TotalSentMessages
		Type: System.Int32
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _TotalReceivedMessages
		Type: System.Int32
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: _TempMaxBytesReceivedPerSecond
		Type: System.Int32
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _TempMaxBytesSentPerSecond
		Type: System.Int32
		Offset in Defining Type: 0x24
		Has Default: False

	Field: Stats
		Type: Stunlock.Network.ServerTransportStats
		Offset in Defining Type: 0x28
		Has Default: False

	Method: Update:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05D75C00
		Ram Offset 0x185d76e00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: timeNow
			Type: System.Double
			Default Value: 
		Parameter 1:
			Name: tickPerSecond
			Type: System.Boolean
			Default Value: 
	Method: UpdatePerSecond:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x05D75BC0
		Ram Offset 0x185d76dc0
		Virtual Method Slot: 65535

	Method: SetPerSecondStats:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05D75BA0
		Ram Offset 0x185d76da0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bytesSentPerSecond
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: bytesReceivedPerSecond
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: packetsSentPerSecond
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: packetsReceivedPerSecond
			Type: System.Int32
			Default Value: 
	Method: SentMessage:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05D75B90
		Ram Offset 0x185d76d90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: lengthBytes
			Type: System.Int32
			Default Value: 
	Method: ReceivedMessage:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05D75B80
		Ram Offset 0x185d76d80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: lengthBytes
			Type: System.Int32
			Default Value: 