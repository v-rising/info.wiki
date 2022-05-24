Type: RemoveHybridRenderingFromServerPrefabsSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.RemoveHybridRenderingFromServerPrefabsSystem
	System.Void OnCreate()
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.Prefab>()
		local1[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<UnityEngine.Rendering.Volume>()
		local1[1] = componentType2

		[instruction error - managed method being called is null]
		this._VolumeQuery = constant19
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.Prefab>()
		local5[0] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<UnityEngine.Rendering.Volume>()
		local5[1] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<UnityEngine.BoxCollider>()
		local5[2] = componentType5

		[instruction error - managed method being called is null]
		this._VolumeBoxColliderQuery = constant30
		Unity.Entities.ComponentType[] local10 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.Prefab>()
		local10[0] = componentType6

		Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.ReadOnly<UnityEngine.Rendering.Volume>()
		local10[1] = componentType7

		Unity.Entities.ComponentType componentType8 = Unity.Entities.ComponentType.ReadOnly<UnityEngine.SphereCollider>()
		local10[2] = componentType8

		[instruction error - managed method being called is null]
		this._VolumeSphereColliderQuery = constant41
		Unity.Entities.ComponentType[] local15 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType9 = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.Prefab>()
		local15[0] = componentType9

		Unity.Entities.ComponentType componentType10 = Unity.Entities.ComponentType.ReadOnly<UnityEngine.Rendering.HighDefinition.HDAdditionalLightData>()
		local15[1] = componentType10

		[instruction error - managed method being called is null]
		this._HDLightQuery = constant50
		Unity.Entities.ComponentType[] local19 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType11 = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.Prefab>()
		local19[0] = componentType11

		Unity.Entities.ComponentType componentType12 = Unity.Entities.ComponentType.ReadOnly<UnityEngine.Light>()
		local19[1] = componentType12

		[instruction error - managed method being called is null]
		this._LightQuery = constant59
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.RemoveHybridRenderingFromServerPrefabsSystem
	System.Void OnUpdate()
		Unity.Entities.EntityQuery _VolumeQuery = this._VolumeQuery

		this.RemoveHybridComponent<UnityEngine.Rendering.Volume>(_VolumeQuery) //(EntityQuery query)
		Unity.Entities.EntityQuery _VolumeBoxColliderQuery = this._VolumeBoxColliderQuery

		this.RemoveHybridComponent<UnityEngine.BoxCollider>(_VolumeBoxColliderQuery) //(EntityQuery query)
		Unity.Entities.EntityQuery _VolumeSphereColliderQuery = this._VolumeSphereColliderQuery

		this.RemoveHybridComponent<UnityEngine.SphereCollider>(_VolumeSphereColliderQuery) //(EntityQuery query)
		Unity.Entities.EntityQuery _HDLightQuery = this._HDLightQuery

		this.RemoveHybridComponent<UnityEngine.Rendering.HighDefinition.HDAdditionalLightData>(_HDLightQuery) //(EntityQuery query)
		Unity.Entities.EntityQuery _LightQuery = this._LightQuery

		this.RemoveHybridComponent<UnityEngine.Light>(_LightQuery) //(EntityQuery query)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.RemoveHybridRenderingFromServerPrefabsSystem
	System.Void RemoveHybridComponent(Unity.Entities.EntityQuery query)
		ulong local2 = 0
		ulong local4 = 0

		System.Boolean isPlaying = UnityEngine.Application.isPlaying

		if (isPlaying == False)

		    UnityEngine.Object.DestroyImmediate()
		else

		    UnityEngine.Object.Destroy()
		endif
        

		Unity.Entities.EntityManager entityManager = base.EntityManager

		[instruction error - managed method being called is null]
		local2 += 1
		endwhile
    
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.RemoveHybridRenderingFromServerPrefabsSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.RemoveHybridRenderingFromServerPrefabsSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


