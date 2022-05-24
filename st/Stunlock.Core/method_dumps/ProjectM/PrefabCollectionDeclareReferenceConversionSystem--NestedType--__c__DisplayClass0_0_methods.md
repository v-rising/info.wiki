Type: <>c__DisplayClass0_0


	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabCollectionDeclareReferenceConversionSystem/<>c__DisplayClass0_0
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabCollectionDeclareReferenceConversionSystem/<>c__DisplayClass0_0
	System.Void <OnUpdate>b__0(ProjectM.PrefabCollectionAuthoring prefabCollection)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.List`1<ProjectM.PrefabCollectionAuthoring/PrefabData> prefabs = prefabCollection.Prefabs

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		      = local2.
		    ulong local8 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality()

		    if (boolean2 == False)

		        if ( != 0)
		            ProjectM.PrefabCollectionDeclareReferenceConversionSystem <>4__this = this.<>4__this

		            UnityEngine.GameObject gameObject = prefabCollection.gameObject
		              = local2.

		            <>4__this.DeclareDependency(gameObject, local8) //(GameObject target, GameObject dependsOn)
		              = local2.

		            if (this.directConversionFlags != gameObject)
		                ProjectM.PrefabCollectionDeclareReferenceConversionSystem <>4__this2 = this.<>4__this
		                  = local2.

		                <>4__this2.DeclareReferencedPrefab(gameObject) //(GameObject prefab)
		            endif
                    
		            local3 += 1

		            .Dispose()

		            if (constant33 != 0)
                        goto INSN_184562781
                    endif

		            if (local3 == 0)
                        goto INSN_18456268B
                    endif
		            System.Int32 -1 = 4294967295

		            INSN_18456268B:

		            System.Collections.Generic.List`1/Enumerator<T> enumerator2 = .GetEnumerator()

		            System.Boolean boolean3 = .MoveNext()

		            if (boolean3 == False)
                        goto INSN_184562728
                    endif

		            .DeclareReferencedAsset(local2) //(Object asset)

		            UnityEngine.GameObject gameObject2 = .gameObject

		            [instruction error - managed method being called is null]

		            INSN_184562728:

		            .Dispose()

		            if (constant50 != 0)
                        goto INSN_184562797
                    endif
		            return
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()

		            INSN_184562781:
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()

		            INSN_184562797:


