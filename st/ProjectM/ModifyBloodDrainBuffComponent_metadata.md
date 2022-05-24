Type: ProjectM.ModifyBloodDrainBuffComponent:
	Base Class: 
		ProjectM.Scripting.GameplayScriptBehaviour

	Interfaces:

	Field: AffectBloodValue
		Type: System.Boolean
		Offset in Defining Type: 0x18
		Has Default: False

	Field: BloodValue
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: ModificationId
		Type: ProjectM.ModificationId
		Offset in Defining Type: 0x20
		Has Default: False

	Field: ModificationIdleId
		Type: ProjectM.ModificationId
		Offset in Defining Type: 0x24
		Has Default: False

	Field: ModificationType
		Type: ProjectM.ModificationType
		Offset in Defining Type: 0x28
		Has Default: False

	Field: ModificationPriority
		Type: System.Int32
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: AffectIdleBloodValue
		Type: System.Boolean
		Offset in Defining Type: 0x30
		Has Default: False

	Field: BloodIdleValue
		Type: System.Single
		Offset in Defining Type: 0x34
		Has Default: False

	Field: ModificationIdleType
		Type: ProjectM.ModificationType
		Offset in Defining Type: 0x38
		Has Default: False

	Field: ModificationIdlePriority
		Type: System.Int32
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: IgnoreIdleDrainWhileActive
		Type: System.Boolean
		Offset in Defining Type: 0x40
		Has Default: False

	Method: Convert:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x04CE9010
		Ram Offset 0x184ce9c10
		Virtual Method Slot: 7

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
	Method: GetRequiredNetworked:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CE9110
		Ram Offset 0x184ce9d10
		Virtual Method Slot: 5

		Parameter 0:
			Name: syncedCollection
			Type: ProjectM.SyncedCollection
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D3F740
		Ram Offset 0x180d40340
		Virtual Method Slot: 65535
