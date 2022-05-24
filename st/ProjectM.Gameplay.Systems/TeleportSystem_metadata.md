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
		File Offset 0x00B87A00
		Ram Offset 0x180b88600
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00B87B30
		Ram Offset 0x180b88730
		Virtual Method Slot: 13

	Method: TeleportCharacter:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00B88A60
		Ram Offset 0x180b89660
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
		File Offset 0x0043DC60
		Ram Offset 0x18043e860
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00B87790
		Ram Offset 0x180b88390
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForTeleportJob_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x00B88DB0
		Ram Offset 0x180b899b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_TeleportJob_RunWithoutJobSystem_0000167C$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00B87740
		Ram Offset 0x180b88340
		Virtual Method Slot: 65535
