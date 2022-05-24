Type: ProjectM.Network.NetworkedComponent:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity
		ProjectM.ContentTesting.IGameObjectContentTest
		ProjectM.INonStaticSpawnedInRuntime

	Static Field: BlockNetcodeErrorLogs
		Type: System.Boolean
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Type
		Type: ProjectM.Network.NetworkedTypeEnum
		Offset in Defining Type: 0x18
		Has Default: False

	Field: SyncTo
		Type: ProjectM.Network.SyncToEnum
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: AlwaysNetworked
		Type: System.Boolean
		Offset in Defining Type: 0x20
		Has Default: False

	Field: DisableWhenNoPlayersInRange
		Type: System.Boolean
		Offset in Defining Type: 0x21
		Has Default: False

	Field: TimeoutAfter
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False

	Field: BasePriority
		Type: System.Single
		Offset in Defining Type: 0x28
		Has Default: False

	Field: SyncRate
		Type: System.Single
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: SyncedTypes
		Type: System.Collections.Generic.List`1<System.String>
		Offset in Defining Type: 0x30
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01D32960
		Ram Offset 0x181d33560
		Virtual Method Slot: 4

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
	Method: DisableIgnoreListServer:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01D33050
		Ram Offset 0x181d33c50
		Virtual Method Slot: 65535

	Method: DisableIgnoreListClient:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01D32ED0
		Ram Offset 0x181d33ad0
		Virtual Method Slot: 65535

	Method: GetSynced:
		Accessibility: Public
		Return Type: ProjectM.SyncedCollection
		File Offset 0x01D33220
		Ram Offset 0x181d33e20
		Virtual Method Slot: 65535

	Method: get_TestGroups:
		Accessibility: Public
		Return Type: ProjectM.ContentTesting.TestGroupFlags
		File Offset 0x0023D960
		Ram Offset 0x18023e560
		Virtual Method Slot: 5

	Method: Test:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01D33230
		Ram Offset 0x181d33e30
		Virtual Method Slot: 6

		Parameter 0:
			Name: context
			Type: ProjectM.ContentTesting.TestContext`1<UnityEngine.GameObject>
			Default Value: 
		Parameter 1:
			Name: outIssues
			Type: System.Collections.Generic.List`1<ProjectM.ContentTesting.ContentIssue>
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01D335C0
		Ram Offset 0x181d341c0
		Virtual Method Slot: 65535
