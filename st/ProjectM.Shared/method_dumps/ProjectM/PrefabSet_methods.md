Type: PrefabSet


	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabSet
	ProjectM.PrefabGUID GetPrefabGuid()
		System.String _Guid = this._Guid

		ProjectM.PrefabGUID prefabGUID = ProjectM.PrefabGUID.FromGuidString(_Guid) //(String assetGuid)
		return prefabGUID



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabSet
	System.Void Convert(Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		Unity.Entities.Entity entity = conversionSystem.CreateAdditionalEntity(this) //(Object uobject)
		System.String _Guid = this._Guid

		ProjectM.PrefabGUID prefabGUID = ProjectM.PrefabGUID.FromGuidString(_Guid) //(String assetGuid)
		System.Int32 local8 = prefabGUID.GuidHash
		System.Int32 local9 = prefabGUID.GuidHash

		System.Boolean boolean = .AddComponentData<ProjectM.PrefabGUID>()
		ulong local11 = 0

		System.Boolean boolean2 = .AddComponentData<Unity.Entities.Prefab>(entity, local11) //(Entity entity, T componentData)

		ProjectM.AssetGuid assetGuid = ProjectM.AssetGuid.FromString()

		System.String name = base.name

		GameDataConversionUtilities.RegisterPrefab()

		Unity.Entities.DynamicBuffer`1<ProjectM.PrefabSetBuffer> dynamicBuffer = .AddBuffer<ProjectM.PrefabSetBuffer>()

		Unity.Entities.DynamicBuffer`1<ProjectM.PrefabSetSourceObjectBuffer> dynamicBuffer2 = .AddBuffer<ProjectM.PrefabSetSourceObjectBuffer>()
		System.Collections.Generic.HashSet`1<ProjectM.PrefabSet> hashSet = new System.Collections.Generic.HashSet`1<ProjectM.PrefabSet>()

		hashSet..ctor()

		ProjectM.PrefabSet.AddPrefabsRecursive()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabSet
	static System.Void AddPrefabsRecursive(ProjectM.PrefabSet prefabSet, Unity.Entities.Entity targetEntity, Unity.Entities.EntityManager dstManager, System.Collections.Generic.HashSet`1<ProjectM.PrefabSet> checkedSets)
		ulong local4 = 0

		System.Boolean boolean = checkedSets.Add(prefabSet) //(T item)

		if (boolean != False)

		    Unity.Entities.DynamicBuffer`1<ProjectM.PrefabSetSourceObjectBuffer> buffer = .GetBuffer<ProjectM.PrefabSetSourceObjectBuffer>()
		    ProjectM.WeakAssetReference`1<ProjectM.PrefabGuidComponent>[] prefabs = prefabSet.Prefabs
		    ulong local9 = 0
		    System.Int32 length = prefabs.Length

		    if (local9 < length)
		        ProjectM.WeakAssetReference`1<ProjectM.PrefabGuidComponent> weakAssetReference = prefabs[local9]

		        if (weakAssetReference != 0)

		            ProjectM.PrefabGUID prefabGUID = weakAssetReference.GetPrefabGUID()
		            System.Int32 local14 = prefabGUID.GuidHash

		            System.Int32 int32 = .Add(local14) //(T elem)
		        endif
                
		        local9 += 1
		    endif
            
		    ProjectM.PrefabSet[] otherSets = prefabSet.OtherSets
		    System.Int32 length2 = otherSets.Length

		    if (local9 >= length2)
                goto INSN_1812011E0
            endif
		    ProjectM.PrefabSet prefabSet = otherSets[local9]

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(prefabSet, prefabSet) //(Object x, Object y)

		    if (boolean2 != False)
                goto INSN_1812011D7
            endif
		    ulong local22 = 0

		    System.Boolean boolean3 = UnityEngine.Object.op_Equality(prefabSet, local22) //(Object x, Object y)

		    if (boolean3 != False)
                goto INSN_1812011D7
            endif

		    ProjectM.PrefabSet.AddPrefabsRecursive()

		    INSN_1812011D7:
		    local9 += 1
		endif
        
		return
		throw new System.IndexOutOfRangeException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabSet
	System.Void .ctor()
		ulong local1 = 0
		ProjectM.WeakAssetReference`1<ProjectM.PrefabGuidComponent>[] local2 = new ProjectM.WeakAssetReference`1<ProjectM.PrefabGuidComponent>[local1]
		this.Prefabs = local2
		ulong local3 = 0
		ProjectM.PrefabSet[] local4 = new ProjectM.PrefabSet[local3]
		this.OtherSets = local4

		base..ctor()
		return


