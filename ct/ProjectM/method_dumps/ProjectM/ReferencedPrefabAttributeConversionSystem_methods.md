Type: ReferencedPrefabAttributeConversionSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.ReferencedPrefabAttributeConversionSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0
		ProjectM.ReferencedPrefabAttributeConversionSystem/<>c__DisplayClass1_0 enumeratorInstance = new ProjectM.ReferencedPrefabAttributeConversionSystem/<>c__DisplayClass1_0()

		enumeratorInstance..ctor()
		enumeratorInstance.<>4__this = this
		ProjectM.ReferencedAssetResult referencedAssetResult = new ProjectM.ReferencedAssetResult()
		ulong local8 = 0
		System.Int64 local9 = 1

		referencedAssetResult..ctor(local9, local9, local8, local4) //(Boolean trackIssues, Boolean trackReferences, List`1 customIssuesList, List`1 customReferencedAssetsList)
		enumeratorInstance.result = referencedAssetResult

		Unity.Entities.EntityQueryBuilder entities = .Entities
		  = entities.
		  = entities.
		  = entities.
		  = entities.

		Unity.Entities.EntityQueryBuilder entityQueryBuilder = .WithNone<ProjectM.ReferencedPrefabAttributeConversionSystem/Handled>()
		  = entityQueryBuilder.
		  = entityQueryBuilder.
		  = entityQueryBuilder.
		  = entityQueryBuilder.
		System.Int32 112 = 112

		..ctor(enumeratorInstance, {'<OnUpdate>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<UnityEngine.Transform>()

		Unity.Entities.EntityQueryBuilder entities2 = .Entities
		  = entities2.
		  = entities2.
		  = entities2.
		  = entities2.

		Unity.Entities.EntityQueryBuilder entityQueryBuilder2 = .WithNone<ProjectM.ReferencedPrefabAttributeConversionSystem/Handled>()
		  = entityQueryBuilder2.
		  = entityQueryBuilder2.
		  = entityQueryBuilder2.
		  = entityQueryBuilder2.
		System.Int32 112 = 112

		..ctor(enumeratorInstance, {'<OnUpdate>b__1' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<UnityEngine.RectTransform>()
		ulong local54 = 0

		System.Boolean blockErrorLogs = ProjectM.ReferencedAssetAttribute.BlockErrorLogs
		ProjectM.ReferencedAssetResult result = enumeratorInstance.result
		System.Collections.Generic.List`1<ProjectM.ReferencedAssetDependency> referencedAssets = result.ReferencedAssets

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()
		T current = enumerator.current
		  = enumerator.

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    if (boolean != True)

		        if ( == 0)

		            base.DeclareReferencedAsset()
		        else

		            if (local61 != 0)
		            endif
                    

		            base.DeclareReferencedPrefab(local4) //(GameObject prefab)
		        endif
                

		        if (boolean != False)
                    goto INSN_1825BBA7D
                endif

		        if (constant80 == 0)
                    goto INSN_1825BBAAD
                endif

		        if (constant80 == 0)
                    goto INSN_1825BBAAD
                endif

		        if (constant80 == 0)
                    goto INSN_1825BBB6D
                endif

		        INSN_1825BBA7D:

		        UnityEngine.GameObject gameObject = .gameObject

		        INSN_1825BBAAD:
		        ulong local68 = 0

		        System.Boolean boolean2 = UnityEngine.Object.op_Inequality(gameObject, local68) //(Object x, Object y)

		        if (boolean2 != False)

		            if ( == 0)
                        goto INSN_1825BBB10
                    endif

		            if (local61 == 0)
                        goto INSN_1825BBB02
                    endif

		            INSN_1825BBB02:

		            base.DeclareDependency()

		            INSN_1825BBB10:

		            [instruction error - managed method being called is null]
		        endif
                

		        .Dispose()

		        if (local72 != 0)
                    goto INSN_1825BBB7B
                endif
		        return

		        INSN_1825BBB6D:
		        throw new System.NullReferenceException()

		        INSN_1825BBB7B:



	Generated Pseudocode:

	Declaring Type: ProjectM.ReferencedPrefabAttributeConversionSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ReferencedPrefabAttributeConversionSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


