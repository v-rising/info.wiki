Type: ProjectM.CreateGameplayEventOnTickAuthoring:
	Base Class: 
		ProjectM.CreateGameplayEventAuthoring

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: Target
		Type: ProjectM.GameplayEventTarget
		Offset in Defining Type: 0x28
		Has Default: False

	Field: TickInterval
		Type: System.Single
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: TickOnSpawn
		Type: System.Boolean
		Offset in Defining Type: 0x30
		Has Default: False

	Field: CallScriptOnTick
		Type: System.Boolean
		Offset in Defining Type: 0x31
		Has Default: False

	Field: MaxTicks
		Type: System.Int32
		Offset in Defining Type: 0x34
		Has Default: False

	Field: RandomTickOffset
		Type: System.Single
		Offset in Defining Type: 0x38
		Has Default: False

	Field: RandomTickInterval
		Type: System.Single
		Offset in Defining Type: 0x3C
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B73D60
		Ram Offset 0x184b74960
		Virtual Method Slot: 9

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: dstManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 2:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005D8820
		Ram Offset 0x1805d9420
		Virtual Method Slot: 65535
