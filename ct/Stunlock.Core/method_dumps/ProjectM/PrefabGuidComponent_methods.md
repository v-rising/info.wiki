Type: PrefabGuidComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabGuidComponent
	System.Int32 get_GuidHash()
		System.Int32 _GuidHash = this._GuidHash
		return _GuidHash



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabGuidComponent
	System.Void set_GuidHash(System.Int32 value)
		this._GuidHash = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabGuidComponent
	System.String get_Guid()
		System.String _Guid = this._Guid
		return _Guid



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabGuidComponent
	System.Void set_Guid(System.String value)
		this._Guid = value



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabGuidComponent
	System.Boolean get_IsAbstractBasePrefab()
		ProjectM.PrefabBoundFlag _IsAbstractBasePrefab = this._IsAbstractBasePrefab

		System.Boolean value = _IsAbstractBasePrefab.GetValue(this) //(Component ownerComponent)
		return value
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabGuidComponent
	ProjectM.PrefabBoundFlag GetIsAbstractBasePrefabFlag()
		ProjectM.PrefabBoundFlag _IsAbstractBasePrefab = this._IsAbstractBasePrefab
		return _IsAbstractBasePrefab



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabGuidComponent
	System.Boolean get_IsPlaceableInWorld()
		ProjectM.PrefabBoundFlag _IsPlaceableInWorld = this._IsPlaceableInWorld

		System.Boolean value = _IsPlaceableInWorld.GetValue(this) //(Component ownerComponent)
		return value
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabGuidComponent
	ProjectM.PrefabBoundFlag GetIsPlaceableInWorld()
		ProjectM.PrefabBoundFlag _IsPlaceableInWorld = this._IsPlaceableInWorld
		return _IsPlaceableInWorld



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabGuidComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		System.String _Guid = this._Guid

		[instruction error - managed method being called is null]

		if ("Convert" == 0)

		    UnityEngine.Transform transform = base.transform

		    UnityEngine.Transform parent = transform.parent
		    ulong local11 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Equality(parent, local11) //(Object x, Object y)

		    if (boolean == False)

		        System.Boolean boolean2 = .AddComponent<ProjectM.ChildPrefabTag>(entity) //(Entity entity)
		    else

		        System.String name = base.name
		        System.String name2 = this.Name

		        [instruction error - managed method being called is null]

		        if (name == 0)
		        endif
                
		        System.String _Guid2 = this._Guid

		        [instruction error - managed method being called is null]

		        if (name == 0)
                    goto INSN_185E87AD8
                endif
		        ulong local21 = 0

		        INSN_185E87AD8:

		        ProjectM.AssetGuid assetGuid = ProjectM.AssetGuid.FromString(local21) //(String hexString)

		        System.String name3 = base.name

		        System.Boolean boolean3 = name3.StartsWith("AB_") //(String value)

		        if (boolean3 != False)
                    goto INSN_185E87B9F
                endif

		        System.String name4 = base.name

		        System.Boolean boolean4 = name4.StartsWith("Buff_") //(String value)

		        if (boolean4 != False)
                    goto INSN_185E87B9F
                endif

		        System.String name5 = base.name

		        System.Boolean boolean5 = name5.StartsWith("BEH_") //(String value)
		        System.Boolean local37 = boolean5 == False

		        INSN_185E87B9F:
		        ulong local38 = 0

		        Unity.Entities.World world = conversionSystem.World

		        ProjectM.PrefabCollectionRegisterEventConversionSystem existingSystem = world.GetExistingSystem<ProjectM.PrefabCollectionRegisterEventConversionSystem>()

		        existingSystem.RegisterPrefab()
		    endif
            

		    System.Boolean boolean6 = .AddComponentData<ProjectM.PrefabGUID>()
		    ulong local50 = 0

		    System.Boolean boolean7 = .AddComponentData<ProjectM.ShouldHaveSpawnTag>(entity, local50) //(Entity entity, T componentData)
		    ulong local52 = 0

		    System.Boolean boolean8 = .AddComponentData<ProjectM.UsesSpawnTag>(entity, local52) //(Entity entity, T componentData)
		    return
		endif
        

		UnityEngine.GameObject gameObject = base.gameObject

		System.String name6 = gameObject.name

		System.String string = .ToString()

		System.String string2 = System.String.Concat("PrefabGuidComponent.Guid is empty for prefab: ", name6, " GuidHash: ", string) //(String str0, String str1, String str2, String str3)

		UnityEngine.GameObject gameObject2 = base.gameObject

		UnityEngine.Debug.LogError(string2, gameObject2) //(Object message, Object context)
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabGuidComponent
	System.Boolean IsSpawnable()

		System.String name = base.name

		System.Boolean boolean = name.StartsWith("AB_") //(String value)

		if (boolean == False)

		    System.String name2 = base.name

		    System.Boolean boolean2 = name2.StartsWith("Buff_") //(String value)

		    if (boolean2 == False)

		        System.String name3 = base.name

		        System.Boolean boolean3 = name3.StartsWith("BEH_") //(String value)
		        System.Boolean local13 = boolean3 == False
		        return local13
		    endif
            
		    ulong local14 = 0
		    return local14
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabGuidComponent
	ProjectM.PrefabGUID GetPrefabGUID()
		System.Int32 _GuidHash = this._GuidHash
		return _GuidHash



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabGuidComponent
	System.Void Reset()



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabGuidComponent
	System.Void OnAfterDuplicate()

		UnityEngine.GameObject gameObject = base.gameObject

		UnityEngine.SceneManagement.Scene scene = gameObject.scene
		System.Int32 local7 = scene.m_Handle

		System.Boolean boolean = UnityEngine.SceneManagement.Scene.op_Inequality()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabGuidComponent
	System.Void OnAfterSceneDuplicate()



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabGuidComponent
	System.Void .ctor()

		base..ctor()
		return


