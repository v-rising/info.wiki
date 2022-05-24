Type: ProjectM.Gameplay.Systems.TeleportSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.Gameplay.Systems.TeleportSystem/<>c__DisplayClass4_0
		ProjectM.Gameplay.Systems.TeleportSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_TeleportJob

	Field: _Query
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _NetworkIdSystem
		Type: ProjectM.Network.NetworkIdSystem
		Offset in Defining Type: 0x28
		Has Default: False

	Field: <>TeleportJob_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <>TeleportJob_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x40
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0229C2C0
		Ram Offset 0x18229d4c0
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0229C3F0
		Ram Offset 0x18229d5f0
		Virtual Method Slot: 13

	Method: TeleportCharacter:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0229D320
		Ram Offset 0x18229e520
		Virtual Method Slot: 65535

		Parameter 0:
			Name: teamChecker
			Type: ProjectM.TeamChecker
			Default Value: 
		Parameter 1:
			Name: entities
			Type: Unity.Collections.NativeList`1<Unity.Entities.Entity>
			Default Value: 
		Parameter 2:
			Name: teleportData
			Type: ProjectM.Network.TeleportDebugEvent
			Default Value: 
		Parameter 3:
			Name: fromCharacter
			Type: ProjectM.Network.FromCharacter
			Default Value: 
		Parameter 4:
			Name: selfCharacterEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 5:
			Name: selfTranslation
			Type: Unity.Transforms.Translation
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C97160
		Ram Offset 0x180c98360
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x0229C050
		Ram Offset 0x18229d250
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForTeleportJob_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x0229D670
		Ram Offset 0x18229e870
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_TeleportJob_RunWithoutJobSystem_0000167C$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0229C000
		Ram Offset 0x18229d200
		Virtual Method Slot: 65535
