Type: TerrainEditorPrefabAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.TerrainEditorPrefabAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local5 = 0
		ulong local6 = 0

		ProjectM.PrefabCollectionAuthoring component = base.GetComponent<ProjectM.PrefabCollectionAuthoring>()

		Unity.Entities.DynamicBuffer`1<ProjectM.TerrainEditorPrefabBuffer> dynamicBuffer = .AddBuffer<ProjectM.TerrainEditorPrefabBuffer>()
		System.Collections.Generic.List`1<ProjectM.PrefabCollectionAuthoring/PrefabData> prefabs = component.Prefabs

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    if (local5 != 0)
		          = local5.
		        ulong local15 = 0

		        System.Boolean boolean2 = UnityEngine.Object.op_Equality(component, local15) //(Object x, Object y)

		        if (boolean2 == False)
		              = local5.

		            ProjectM.PrefabGuidComponent component2 = component.GetComponent<ProjectM.PrefabGuidComponent>()
		            ulong local19 = 0

		            System.Boolean boolean3 = UnityEngine.Object.op_Equality(component2, local19) //(Object x, Object y)

		            if (boolean3 == False)
		                  = local5.

		                Unity.Entities.Entity entity = conversionSystem.TryGetPrimaryEntity(local19) //(Object uobject)

		                System.Int32 guidHash = component2.GuidHash

		                System.Int32 int32 = .Add()
		            endif
                    

		            .Dispose()

		            if (local26 != 0)
                        goto INSN_1837079CE
                    endif
		            return
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()

		            INSN_1837079CE:



	Generated Pseudocode:

	Declaring Type: ProjectM.TerrainEditorPrefabAuthoring
	System.Void .ctor()

		base..ctor()
		return


