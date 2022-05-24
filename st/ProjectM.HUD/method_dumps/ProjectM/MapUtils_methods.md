Type: MapUtils


	Generated Pseudocode:

	Declaring Type: ProjectM.MapUtils
	static UnityEngine.Vector3 GetAnchoredPosition(UnityEngine.Matrix4x4 worldToAnchoredSpace, Unity.Mathematics.float2 worldPos)

		UnityEngine.Vector3 vector3 = .MultiplyPoint()
		System.Single single = vector3.z
		worldToAnchoredSpace.m20 = single
		return worldToAnchoredSpace



	Generated Pseudocode:

	Declaring Type: ProjectM.MapUtils
	static UnityEngine.Vector3 GetWorldPositionFromAnchoredPosition(UnityEngine.Matrix4x4 worldToAnchoredSpace, Unity.Mathematics.float2 anchoredPosition)
		ulong local2 = 0

		UnityEngine.Matrix4x4 inverse = worldToAnchoredSpace.inverse
		System.Single single = inverse.m01
		System.Single single2 = inverse.m02
		ulong local9 = 0
		System.Single single3 = inverse.m03

		UnityEngine.Vector3 vector3 = .MultiplyPoint()
		System.Single single4 = vector3.z
		worldToAnchoredSpace.m20 = single4
		return worldToAnchoredSpace



	Generated Pseudocode:

	Declaring Type: ProjectM.MapUtils
	static System.Void UpdateMatrixGlobalMap(UnityEngine.Matrix4x4& projectionMatrix, UnityEngine.Vector2 textureSize, System.Single mapRotation, System.Single zoom, UnityEngine.Matrix4x4& worldToAnchoredSpace)
		System.Single local6 =  * 0.5
		System.Single local7 =  * 0.5

		UnityEngine.Matrix4x4 matrix4x4 = UnityEngine.Matrix4x4.Scale()
		ulong local10 = 0
		zoom = mapRotation
		ulong local11 = 0
		System.Single single = matrix4x4.m01
		ulong local15 = 0

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Euler(1, local15, local11) //(Single x, Single y, Single z)

		UnityEngine.Matrix4x4 matrix4x42 = UnityEngine.Matrix4x4.TRS()

		UnityEngine.Matrix4x4 matrix4x43 = UnityEngine.Matrix4x4.op_Multiply()
		System.Single single2 = projectionMatrix.m01

		UnityEngine.Matrix4x4 matrix4x44 = UnityEngine.Matrix4x4.op_Multiply()
		System.Single single3 = matrix4x44.m01
		System.Single single4 = matrix4x44.m02
		System.Single single5 = matrix4x44.m03
		matrix4x44.m00 = constant17
		matrix4x44.m01 = single3
		matrix4x44.m02 = single4
		matrix4x44.m03 = single5
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MapUtils
	static UnityEngine.Quaternion WorldRotationToIconRotation(Unity.Mathematics.quaternion rotationInWorld, System.Single adjustRotation)
		ulong local2 = 0

		[instruction error - managed method being called is null]

		UnityEngine.Vector3 eulerAngles = .eulerAngles

		UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Euler()
		rotationInWorld.value = constant15
		return rotationInWorld



	Generated Pseudocode:

	Declaring Type: ProjectM.MapUtils
	static System.Boolean TryGetLocalPlayerData(ProjectM.UI.UIDataSystem/LocalUserData& localUserData, Unity.Entities.Entity& localPlayer, Unity.Entities.Entity& localUser, Unity.Entities.Entity& cameraEntity)
		Unity.Entities.Entity controlledEntity = localUserData.ControlledEntity
		localPlayer.Index = controlledEntity
		localUser.Index = constant1
		Unity.Entities.Entity cameraEntity = localUserData.CameraEntity
		cameraEntity.Index = cameraEntity

		System.Boolean hasLocalControlled = localUserData.HasLocalControlled

		if (hasLocalControlled != False)

		    System.Boolean hasLocalUser = localUserData.HasLocalUser

		    if (hasLocalUser != False)

		        System.Boolean hasCamera = localUserData.HasCamera
		        return hasCamera
		    endif
            
		    ulong local12 = 0
		    return local12



	Generated Pseudocode:

	Declaring Type: ProjectM.MapUtils
	static System.Boolean TryGetPositionWorldZone(Unity.Entities.EntityManager entityManager, Unity.Collections.NativeHashMap`2<ProjectM.Terrain.TerrainChunk,Unity.Entities.Entity> terrainChunkMetadatas, Unity.Mathematics.float3 position, ProjectM.Terrain.WorldZone& zoneType)

		ProjectM.Terrain.TerrainChunk terrainChunk = ProjectM.Terrain.TerrainChunk.FromPosition()

		System.Boolean boolean = terrainChunkMetadatas.TryGetValue()

		if (boolean == False)
		else

		    ProjectM.Terrain.TerrainChunkMetadata componentData = .GetComponentData<ProjectM.Terrain.TerrainChunkMetadata>()
		      = componentData.
		      = componentData.
		    zoneType.value__ = 0
		endif
        
		return True



	Generated Pseudocode:

	Declaring Type: ProjectM.MapUtils
	static System.Boolean TryGetZoneActiveMission(ProjectM.Terrain.MapZoneData& zone, Unity.Entities.DynamicBuffer`1<ProjectM.ActiveServantMission> activeServantMissions, ProjectM.ActiveServantMission& result)
		ulong local3 = 0

		System.Int32 length = activeServantMissions.Length

		if (length > 0)

		    T item = .Item

		    [instruction error - managed method being called is null]

		    if (item != 0)
                goto INSN_18107AB41
            endif
		    local3 += 1

		    System.Int32 length2 = activeServantMissions.Length
		endif
        
		ulong local10 = 0
		result.MissionID = local10
		result.MissionStartTime = local10
		result.MissionLength = local10
		result.Servant1 = local10
		result.Servant1._Entity.Version = local10
		result.Servant2._Entity = local10
		result.Servant3 = local10
		result.Servant3._Entity.Version = local10
		return local10

		INSN_18107AB41:

		T item2 = .Item
		  = .
		  = .
		  = .
		result.MissionID = constant15
		result.MissionLength = 
		result.Servant1._Entity.Version = 
		result.Servant3 = 


