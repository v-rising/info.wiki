Type: ProjectM.UI.RevealMapPresentationSystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Nested Types:
		ProjectM.UI.RevealMapPresentationSystem/<>c__DisplayClass6_0
		ProjectM.UI.RevealMapPresentationSystem/<>c__DisplayClass8_0
		ProjectM.UI.RevealMapPresentationSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
		ProjectM.UI.RevealMapPresentationSystem/ProjectM.UI.<>c__DisplayClass_FindMapZone

	Static Field: RevealFullMap
		Type: System.Boolean
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _RevealTexture
		Type: UnityEngine.Texture2D
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _RevealTextureValid
		Type: System.Boolean
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _ZoneOverride
		Type: System.Nullable`1<ProjectM.Terrain.WorldZone>
		Offset in Defining Type: 0x24
		Has Default: False

	Field: <>OnUpdate_LambdaJob0_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x30
		Has Default: False

	Field: <>FindMapZone_entityQuery
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x38
		Has Default: False

	Field: <>FindMapZone_profilerMarker
		Type: Unity.Profiling.ProfilerMarker
		Offset in Defining Type: 0x48
		Has Default: False

	Field: _SingletonEntityQuery_LocalUser_32
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x50
		Has Default: False

	Field: _SingletonEntityQuery_LocalCharacter_33
		Type: Unity.Entities.EntityQuery
		Offset in Defining Type: 0x60
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02747840
		Ram Offset 0x182748a40
		Virtual Method Slot: 5

	Method: GetRevealTexture:
		Accessibility: Public
		Return Type: UnityEngine.Texture2D
		File Offset 0x027473C0
		Ram Offset 0x1827485c0
		Virtual Method Slot: 65535

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x027478B0
		Ram Offset 0x182748ab0
		Virtual Method Slot: 13

	Method: SetZoneOverride:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02748040
		Ram Offset 0x182749240
		Virtual Method Slot: 65535

		Parameter 0:
			Name: zoneOverride
			Type: ProjectM.Terrain.WorldZone
			Default Value: 
	Method: TryFindZoneEntity:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x027480A0
		Ram Offset 0x1827492a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: currentChunk
			Type: ProjectM.Terrain.TerrainChunk
			Default Value: 
		Parameter 1:
			Name: zoneType
			Type: ProjectM.Terrain.WorldZone
			Default Value: 
		Parameter 2:
			Name: zoneEntity
			Type: Unity.Entities.Entity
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
		File Offset 0x02747470
		Ram Offset 0x182748670
		Virtual Method Slot: 4

	Method: <>GetEntityQuery_ForFindMapZone_From:
		Accessibility: Public
		Return Type: Unity.Entities.EntityQuery
		File Offset 0x02748260
		Ram Offset 0x182749460
		Virtual Method Slot: 65535

		Parameter 0:
			Name: componentSystem
			Type: Unity.Entities.ComponentSystemBase
			Default Value: 
	Method: Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00000F6C$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02747420
		Ram Offset 0x182748620
		Virtual Method Slot: 65535

	Method: Initialize$<>c__DisplayClass_FindMapZone_RunWithoutJobSystem_00000F73$BurstDirectCall:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027473D0
		Ram Offset 0x1827485d0
		Virtual Method Slot: 65535
