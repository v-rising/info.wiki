Type: CheckBadDestroyTagsSystem_AddTag


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.CheckBadDestroyTagsSystem_AddTag
	System.Void OnCreate()
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.DestroyTag>()
		local1[0] = componentType

		[instruction error - managed method being called is null]
		ulong local4 = 0
		this._Query = constant15

		..ctor()
		this.DestroyedEntities = local4
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.CheckBadDestroyTagsSystem_AddTag
	System.Void OnDestroy()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.CheckBadDestroyTagsSystem_AddTag
	System.Void OnUpdate()
		System.Int32 2 = 2

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .ToEntityArray()

		this.UpdateDestroyedEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.CheckBadDestroyTagsSystem_AddTag
	System.Void UpdateDestroyedEntities(Unity.Collections.NativeArray`1<Unity.Entities.Entity> destroyedEntities)
		System.Int32 m_Length = destroyedEntities.m_Length
		System.Int32 m_Length2 = this.DestroyedEntities.m_Length

		if (m_Length2 < m_Length)
		    throw new System.MissingMethodException()
		    ulong local5 = 0

		    ..ctor()
		    this.DestroyedEntities = local5
		    System.Int32 m_Length3 = this.DestroyedEntities.m_Length

		    System.String string = System.String.Format()

		    UnityEngine.Debug.LogWarning(string) //(Object message)
		    System.Int32 m_Length4 = this.DestroyedEntities.m_Length
		endif
        
		Unity.Collections.NativeArray`1<Unity.Entities.Entity> destroyedEntities = this.DestroyedEntities

		Unity.Collections.NativeArray`1.Copy()
		this.NumOfDestroyedEntitiesThisFrame = m_Length
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.CheckBadDestroyTagsSystem_AddTag
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.CheckBadDestroyTagsSystem_AddTag
	System.Void OnCreateForCompiler()

		base..ctor()
		return


