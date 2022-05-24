Type: DisableHybridRenderingObjectsOnServerSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.DisableHybridRenderingObjectsOnServerSystem
	System.Void OnCreate()
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<UnityEngine.Rendering.Volume>()
		local1[0] = componentType

		[instruction error - managed method being called is null]
		this._VolumeQuery = constant17
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<UnityEngine.Rendering.Volume>()
		local4[0] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<UnityEngine.BoxCollider>()
		local4[1] = componentType3

		[instruction error - managed method being called is null]
		this._VolumeBoxColliderQuery = constant26
		Unity.Entities.ComponentType[] local8 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<UnityEngine.Rendering.Volume>()
		local8[0] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<UnityEngine.SphereCollider>()
		local8[1] = componentType5

		[instruction error - managed method being called is null]
		this._VolumeSphereColliderQuery = constant35
		Unity.Entities.ComponentType[] local12 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<UnityEngine.Rendering.HighDefinition.HDAdditionalLightData>()
		local12[0] = componentType6

		[instruction error - managed method being called is null]
		this._HDLightQuery = constant42
		Unity.Entities.ComponentType[] local15 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.ReadOnly<UnityEngine.Light>()
		local15[0] = componentType7

		[instruction error - managed method being called is null]
		this._LightQuery = constant48

		base.RequireSingletonForUpdate<ProjectM.LoadToTargetWorld>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.DisableHybridRenderingObjectsOnServerSystem
	System.Void OnUpdate()

		ProjectM.LoadToTargetWorld singleton = .GetSingleton<ProjectM.LoadToTargetWorld>()

		if (singleton > 2)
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
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.DisableHybridRenderingObjectsOnServerSystem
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

	Declaring Type: ProjectM.Terrain.DisableHybridRenderingObjectsOnServerSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.DisableHybridRenderingObjectsOnServerSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.ComponentType[] local2 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.LoadToTargetWorld>()
		local2[0] = componentType

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_LoadToTargetWorld_0 = constant12
		return
		throw new System.NullReferenceException()


