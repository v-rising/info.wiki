Type: ProjectM.MapUtils:
	Base Class: 
		System.Object

	Interfaces:

	Method: GetAnchoredPosition:
		Accessibility: Public
		Return Type: UnityEngine.Vector3
		File Offset 0x0285BB90
		Ram Offset 0x18285cd90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: worldToAnchoredSpace
			Type: UnityEngine.Matrix4x4
			Default Value: 
		Parameter 1:
			Name: worldPos
			Type: Unity.Mathematics.float2
			Default Value: 
	Method: GetWorldPositionFromAnchoredPosition:
		Accessibility: Public
		Return Type: UnityEngine.Vector3
		File Offset 0x0285BBF0
		Ram Offset 0x18285cdf0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: worldToAnchoredSpace
			Type: UnityEngine.Matrix4x4
			Default Value: 
		Parameter 1:
			Name: anchoredPosition
			Type: Unity.Mathematics.float2
			Default Value: 
	Method: UpdateMatrixGlobalMap:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0285BF80
		Ram Offset 0x18285d180
		Virtual Method Slot: 65535

		Parameter 0:
			Name: projectionMatrix
			Type: UnityEngine.Matrix4x4
			Default Value: 
		Parameter 1:
			Name: textureSize
			Type: UnityEngine.Vector2
			Default Value: 
		Parameter 2:
			Name: mapRotation
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: zoom
			Type: System.Single
			Default Value: 
		Parameter 4:
			Name: worldToAnchoredSpace
			Type: UnityEngine.Matrix4x4
			Default Value: 
	Method: WorldRotationToIconRotation:
		Accessibility: Public
		Return Type: UnityEngine.Quaternion
		File Offset 0x0285C1A0
		Ram Offset 0x18285d3a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: rotationInWorld
			Type: Unity.Mathematics.quaternion
			Default Value: 
		Parameter 1:
			Name: adjustRotation
			Type: System.Single
			Default Value: 0
	Method: TryGetLocalPlayerData:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0285BCC0
		Ram Offset 0x18285cec0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localUserData
			Type: ProjectM.UI.UIDataSystem/LocalUserData
			Default Value: 
		Parameter 1:
			Name: localPlayer
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: localUser
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: cameraEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: TryGetPositionWorldZone:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0285BD10
		Ram Offset 0x18285cf10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: terrainChunkMetadatas
			Type: Unity.Collections.NativeHashMap`2<ProjectM.Terrain.TerrainChunk, Unity.Entities.Entity>
			Default Value: 
		Parameter 2:
			Name: position
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 3:
			Name: zoneType
			Type: ProjectM.Terrain.WorldZone
			Default Value: 
	Method: TryGetZoneActiveMission:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0285BE60
		Ram Offset 0x18285d060
		Virtual Method Slot: 65535

		Parameter 0:
			Name: zone
			Type: ProjectM.Terrain.MapZoneData
			Default Value: 
		Parameter 1:
			Name: activeServantMissions
			Type: Unity.Entities.DynamicBuffer`1<ProjectM.ActiveServantMission>
			Default Value: 
		Parameter 2:
			Name: result
			Type: ProjectM.ActiveServantMission
			Default Value: 