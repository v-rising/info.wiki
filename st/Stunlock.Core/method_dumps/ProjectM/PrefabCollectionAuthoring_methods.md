Type: PrefabCollectionAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabCollectionAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local5 = 0
		ulong local6 = 0

		System.Boolean boolean = .AddComponent<ProjectM.PrefabCollectionTag>(entity) //(Entity entity)
		System.Collections.Generic.List`1<UnityEngine.Object> otherAssets = this.OtherAssets

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean2 = .MoveNext()

		if (boolean2 != False)

		    if (boolean2 != False)
		    endif
            

		    .Dispose()

		    if (local13 != 0)
                goto INSN_184560C5A
            endif
		    return

		    INSN_184560C5A:



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabCollectionAuthoring
	static ProjectM.PrefabCollectionAuthoring/PrefabConvertFlags GetDirectConversionFlags()
		return 4



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabCollectionAuthoring
	System.Void .ctor()
		System.Collections.Generic.List`1<ProjectM.PrefabCollectionAuthoring/PrefabData> list = new System.Collections.Generic.List`1<ProjectM.PrefabCollectionAuthoring/PrefabData>()

		list..ctor()
		this.Prefabs = list
		System.Collections.Generic.List`1<UnityEngine.Object> list2 = new System.Collections.Generic.List`1<UnityEngine.Object>()

		list2..ctor()
		this.OtherAssets = list2

		base..ctor()
		return


