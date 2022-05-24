Type: ProjectM.ServerDebugViewData:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData
		Unity.Entities.ISingletonData

	Field: HasData
		Type: System.Boolean
		Offset in Defining Type: 0x0
		Has Default: False

	Field: FrameCounter
		Type: System.Int32
		Offset in Defining Type: 0x4
		Has Default: False

	Field: Fps
		Type: System.Int32
		Offset in Defining Type: 0x8
		Has Default: False

	Field: FrameTimeMs
		Type: System.Single
		Offset in Defining Type: 0xC
		Has Default: False

	Field: EntitiesEnabled
		Type: System.Int32
		Offset in Defining Type: 0x10
		Has Default: False

	Field: EntitiesDisabled
		Type: System.Int32
		Offset in Defining Type: 0x14
		Has Default: False

	Field: NetworkedEntities
		Type: System.Int32
		Offset in Defining Type: 0x18
		Has Default: False

	Field: NetworkStatsTime
		Type: System.Double
		Offset in Defining Type: 0x20
		Has Default: False

	Field: BytesSentPerSecond
		Type: System.Int32
		Offset in Defining Type: 0x28
		Has Default: False

	Field: BytesReceivedPerSecond
		Type: System.Int32
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: MessagesMaxBytesSentPerSecond
		Type: System.Int32
		Offset in Defining Type: 0x30
		Has Default: False

	Field: MessagesMaxBytesReceivedPerSecond
		Type: System.Int32
		Offset in Defining Type: 0x34
		Has Default: False

	Field: MessagesSentPerSecond
		Type: System.Int32
		Offset in Defining Type: 0x38
		Has Default: False

	Field: MessagesReceivedPerSecond
		Type: System.Int32
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: PacketsSentPerSecond
		Type: System.Int32
		Offset in Defining Type: 0x40
		Has Default: False

	Field: PacketsReceivedPerSecond
		Type: System.Int32
		Offset in Defining Type: 0x44
		Has Default: False

	Field: AiEnabledCount
		Type: System.Int32
		Offset in Defining Type: 0x48
		Has Default: False

	Field: AiHighPriorityCount
		Type: System.Int32
		Offset in Defining Type: 0x4C
		Has Default: False

	Method: GetData:
		Accessibility: Public
		Return Type: ProjectM.ServerDebugViewData
		File Offset 0x048C66D0
		Ram Offset 0x1848c72d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: systemBase
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 