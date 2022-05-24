Type: ProjectM.Network.UserEntityNetworkState:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IBufferElementData

	Field: NextSendTime
		Type: System.Double
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Generation
		Type: System.Int32
		Offset in Defining Type: 0x8
		Has Default: False

	Field: LastAckedServerFrame
		Type: System.Int32
		Offset in Defining Type: 0xC
		Has Default: False

	Field: LastFrameSent
		Type: System.Int32
		Offset in Defining Type: 0x10
		Has Default: False

	Field: NumOfTimesSyncedSinceReset
		Type: System.Byte
		Offset in Defining Type: 0x14
		Has Default: False

	Field: HasBeenSentEntity
		Type: System.Boolean
		Offset in Defining Type: 0x15
		Has Default: False
