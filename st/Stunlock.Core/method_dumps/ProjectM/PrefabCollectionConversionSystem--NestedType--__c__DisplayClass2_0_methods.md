Type: <>c__DisplayClass2_0


	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabCollectionConversionSystem/<>c__DisplayClass2_0
	System.Void .ctor()
		ulong local1 = 0

		base.OnStartParsing(local1) //(SmallXmlParser parser)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabCollectionConversionSystem/<>c__DisplayClass2_0
	System.Void <OnUpdate>b__0(ProjectM.PrefabCollectionAuthoring prefabCollection)
		ulong local3 = 0
		ulong local4 = 0
		ProjectM.PrefabCollectionConversionSystem <>4__this = this.<>4__this
		ProjectM.PrefabCollectionAuthoring prefabCollection = <>4__this.PrefabCollection
		ulong local10 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(prefabCollection, local10) //(Object x, Object y)

		if (boolean != False)

		    UnityEngine.Debug.LogWarning("Multiple GameData exists during a single conversion? This might be problematic!") //(Object message)
		endif
        
		ProjectM.PrefabCollectionConversionSystem <>4__this2 = this.<>4__this
		<>4__this2.PrefabCollection = prefabCollection
		ProjectM.PrefabCollectionConversionSystem <>4__this3 = this.<>4__this

		Unity.Entities.Entity primaryEntity = <>4__this3.GetPrimaryEntity(prefabCollection) //(Component component)
		ProjectM.PrefabCollectionConversionSystem <>4__this4 = this.<>4__this

		if (<>4__this4.SilentConversion == local4)
            goto INSN_1845629AA
        endif

		Unity.Entities.EntityManager dstEntityManager = <>4__this4.DstEntityManager

		System.Boolean boolean2 = .AddComponent<ProjectM.SilentPrefabConversionTag>(primaryEntity) //(Entity entity)
		ProjectM.PrefabCollectionConversionSystem <>4__this5 = this.<>4__this

		INSN_1845629AA:

		Unity.Entities.EntityManager dstEntityManager2 = <>4__this5.DstEntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.PrefabCollectionBuffer> dynamicBuffer = .AddBuffer<ProjectM.PrefabCollectionBuffer>()
		System.Collections.Generic.List`1<ProjectM.PrefabCollectionAuthoring/PrefabData> prefabs = prefabCollection.Prefabs

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean3 = .MoveNext()

		if (boolean3 == False)
            goto INSN_184562E74
        endif
		  = local3.

		System.Boolean boolean4 = boolean3.HasFlag(local31) //(Enum flag)

		if (boolean4 == False)
            goto INSN_184562A20
        endif
		  = local3.

		ProjectM.PrefabGUID prefabGUID = ProjectM.PrefabGUID.FromGuidString()
		  = local3.

		ProjectM.AssetGuid assetGuid = ProjectM.AssetGuid.FromString()
		  = local3.

		System.String fileNameWithoutExtension = System.IO.Path.GetFileNameWithoutExtension()

		..ctor(fileNameWithoutExtension) //(String source)

		if (this.enableConvertOnDemand != False)
            goto INSN_184562BBD
        endif
		ulong local52 = 0

		INSN_184562BBD:
		  = local3.

		System.Boolean boolean5 = local53.HasFlag(local55) //(Enum flag)

		System.Int32 int32 = .Add()
		System.Int64 local67 = 6
		System.String[] local68 = new System.String[6]
		local68[0] = "Failed! AssetGUID '"
		  = local52.
		local68[1] = this
		local68[2] = "', Path: "
		  = local52.
		local68[3] = this
		local68[4] = ", Prefab: "
		  = local52.

		System.Boolean boolean6 = UnityEngine.Object.op_Inequality()

		if (boolean6 == False)
            goto INSN_184562F1F
        endif
		  = local52.

		if (this != 0)
            goto INSN_184562F13
        endif

		INSN_184562E74:

		.Dispose()

		if (boolean3 != False)
            goto INSN_184562FC5
        endif
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()

		INSN_184562F13:

		System.String name = local83.name

		INSN_184562F1F:
		throw new System.IndexOutOfRangeException()

		System.String string = System.String.Concat()

		UnityEngine.Debug.LogError(string) //(Object message)
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_184562FC5:


