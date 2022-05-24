Type: ProjectM.AiUtility:
	Base Class: 
		System.Object

	Interfaces:

	Method: IsNpcsEnabled:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x027ACB10
		Ram Offset 0x1827add10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: serverDebugSettings
			Type: SingletonAccessor`1<ProjectM.SyncedServerDebugSettings>
			Default Value: 
	Method: IsNpcsEnabled:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x027AC980
		Ram Offset 0x1827adb80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
	Method: SetAiDebugEnabled:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027ACB90
		Ram Offset 0x1827add90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: system
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
		Parameter 1:
			Name: enableAiDebug
			Type: System.Boolean
			Default Value: 
	Method: TryGetTargetPositionFromNetworkedEntity:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x027ACDA0
		Ram Offset 0x1827adfa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: ProjectM.NetworkedEntity
			Default Value: 
		Parameter 1:
			Name: getTranslation
			Type: Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation>
			Default Value: 
		Parameter 2:
			Name: targetPosition
			Type: Unity.Mathematics.float2
			Default Value: 
	Method: SetAimInputs:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027ACCE0
		Ram Offset 0x1827adee0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 1:
			Name: targetPosition
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 2:
			Name: y
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: entityInput
			Type: ProjectM.EntityInput
			Default Value: 
	Method: GetAimDirection:
		Accessibility: Private
		Return Type: Unity.Mathematics.float3
		File Offset 0x027AC420
		Ram Offset 0x1827ad620
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 1:
			Name: targetPosition
			Type: Unity.Mathematics.float2
			Default Value: 
		Parameter 2:
			Name: y
			Type: System.Single
			Default Value: 
	Method: IsCooldownsDisabled:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x027AC910
		Ram Offset 0x1827adb10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: serverDebugSettings
			Type: SingletonAccessor`1<ProjectM.SyncedServerDebugSettings>
			Default Value: 
	Method: GetServerTime:
		Accessibility: Public
		Return Type: System.Double
		File Offset 0x027AC7A0
		Ram Offset 0x1827ad9a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: accessor
			Type: SingletonAccessor`1<ProjectM.ServerTime>
			Default Value: 
	Method: GetTimeOfDay:
		Accessibility: Public
		Return Type: ProjectM.TimeOfDay
		File Offset 0x027AC810
		Ram Offset 0x1827ada10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: accessor
			Type: SingletonAccessor`1<ProjectM.DayNightCycle>
			Default Value: 
	Method: GetMinionCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x027AC640
		Ram Offset 0x1827ad840
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
	Method: GetMaxMinions:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x027AC460
		Ram Offset 0x1827ad660
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 