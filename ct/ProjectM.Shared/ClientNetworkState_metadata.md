Type: ProjectM.Network.ClientNetworkState:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData
		Unity.Entities.ISingletonData

	Field: LocalUserIndex
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: LocalUserGeneration
		Type: System.Int32
		Offset in Defining Type: 0x4
		Has Default: False

	Field: LastServerFrameReceived
		Type: System.Int32
		Offset in Defining Type: 0x8
		Has Default: False

	Field: BufferPositionBits
		Type: System.Int32
		Offset in Defining Type: 0xC
		Has Default: False

	Field: LastClientFrameReceivedPacket
		Type: System.Int32
		Offset in Defining Type: 0x10
		Has Default: False

	Field: LastClientUnscaledTimeReceivedPacket
		Type: System.Single
		Offset in Defining Type: 0x14
		Has Default: False
