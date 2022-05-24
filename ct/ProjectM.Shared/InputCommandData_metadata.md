Type: ProjectM.Network.InputCommandData:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: LastClientCommandTime
		Type: System.Double
		Offset in Defining Type: 0x0
		Has Default: False

	Field: LastHandledClientCommandTime
		Type: System.Double
		Offset in Defining Type: 0x8
		Has Default: False

	Field: TotalExecutedCommandDelta
		Type: System.Double
		Offset in Defining Type: 0x10
		Has Default: False

	Field: AllowedExecutedCommandDelta
		Type: System.Double
		Offset in Defining Type: 0x18
		Has Default: False

	Field: LastServerTimeReceivedCommand
		Type: System.Double
		Offset in Defining Type: 0x20
		Has Default: False

	Field: LastClientFrameReceivedByServer
		Type: System.Int32
		Offset in Defining Type: 0x28
		Has Default: False

	Field: Controller
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x2C
		Has Default: False
