Type: DropTableComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.DropTableComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		System.Collections.Generic.List`1<ProjectM.DropTableDataAsset> dropTableAssets = this.DropTableAssets

		if (dropTableAssets != 0)

		    if ( > 0)

		        System.Boolean boolean = .HasComponent<ProjectM.DropTable>(entity) //(Entity entity)

		        if (boolean == False)
		            ulong local7 = 0

		            System.Boolean boolean2 = .AddComponentData<ProjectM.DropTable>(entity, local7) //(Entity entity, T componentData)
		        endif
                

		        System.Boolean boolean3 = .HasComponent<ProjectM.DropTableBuffer>(entity) //(Entity entity)

		        if (boolean3 != False)
                    goto INSN_1824F2C50
                endif

		        Unity.Entities.DynamicBuffer`1<ProjectM.DropTableBuffer> dynamicBuffer = .AddBuffer<ProjectM.DropTableBuffer>(entity) //(Entity entity)

		        INSN_1824F2C50:

		        Unity.Entities.DynamicBuffer`1<ProjectM.DropTableBuffer> buffer = .GetBuffer<ProjectM.DropTableBuffer>(entity) //(Entity entity)
		        System.Collections.Generic.List`1<ProjectM.DropTableDataAsset> dropTableAssets2 = this.DropTableAssets
		        ulong local13 = 0
		        System.Int32 32 = 32

		        while (local13 < )
		            ulong local14 = 0

		            System.ThrowHelper.ThrowArgumentOutOfRangeException()
		            T[] _items = dropTableAssets2._items
		             local16 = _items[]

		            System.Boolean boolean4 = UnityEngine.Object.op_Equality()

		            if (boolean4 == False)
		                  = .

		                System.Int32 hashCode = local16.GetHashCode()
		                  = .

		                System.Int32 int32 = local16.Add()
		            endif
                    
		            System.Collections.Generic.List`1<ProjectM.DropTableDataAsset> dropTableAssets3 = this.DropTableAssets
		            local13 += 1
		             += 8
		        endwhile
                
		        ProjectM.DropTriggerType dropTrigger = this.DropTrigger

		        if (dropTrigger == 0)
                    goto INSN_1824F2DF8
                endif

		        if (dropTrigger == 0)
                    goto INSN_1824F2DC9
                endif

		        if (dropTrigger == 0)
                    goto INSN_1824F2DAE
                endif

		        if (dropTrigger != 1)
                    goto INSN_1824F2DAE
                endif

		        System.Boolean boolean5 = dropTrigger.HasComponent<ProjectM.DropTableOnSalvageDestroy>(entity) //(Entity entity)

		        if (boolean5 != False)
                    goto INSN_1824F2DAE
                endif
		        ulong local27 = 0

		        System.Boolean boolean6 = dropTrigger.AddComponentData<ProjectM.DropTableOnSalvageDestroy>(entity, local27) //(Entity entity, T componentData)

		        INSN_1824F2DAE:
		    endif
            
		    return

		    INSN_1824F2DC9:

		    System.Boolean boolean7 = .HasComponent<ProjectM.DropTableOnDeath>(entity) //(Entity entity)

		    if (boolean7 != False)
                goto INSN_1824F2DAE
            endif
		    ulong local30 = 0

		    System.Boolean boolean8 = .AddComponentData<ProjectM.DropTableOnDeath>(entity, local30) //(Entity entity, T componentData)

		    INSN_1824F2DF8:

		    System.Boolean boolean9 = .HasComponent<ProjectM.DropTableOnDestroy>(entity) //(Entity entity)

		    if (boolean9 != False)
                goto INSN_1824F2DAE
            endif
		    ulong local33 = 0

		    System.Boolean boolean10 = .AddComponentData<ProjectM.DropTableOnDestroy>(entity, local33) //(Entity entity, T componentData)
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DropTableComponent
	System.Void ProjectM.Shared.IChunkSummaryDataSource.FillTree(ProjectM.Shared.ChunkSummaryBuilder summary)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0
		System.Collections.Generic.List`1<ProjectM.DropTableDataAsset> dropTableAssets = this.DropTableAssets

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		    ulong local9 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality(local2, local9) //(Object x, Object y)

		    if (boolean2 == False)
		          = local2.

		        System.Int32 hashCode = local2.GetHashCode()

		        ProjectM.DropTableDataAsset dropTableDataAsset = summary.AdjustForRemapping<ProjectM.DropTableDataAsset>()

		        summary.ProcessChild(dropTableDataAsset, 1, 1) //(Object obj, Int32 quantity, Single resourceMultiplier)
		    endif
            

		    .Dispose()

		    if (local13 != 0)
                goto INSN_1824F3003
            endif
		    return
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_1824F3003:



	Generated Pseudocode:

	Declaring Type: ProjectM.DropTableComponent
	static System.Void RunPrefabTest(ProjectM.ContentTesting.TestContext`1<UnityEngine.GameObject> context, System.Collections.Generic.List`1<ProjectM.ContentTesting.ContentIssue> outIssues)

		if (constant1 == 0)
		endif
        
		  = context.

		ProjectM.DropTableComponent[] components = context.GetComponents<ProjectM.DropTableComponent>()
		System.Collections.Generic.HashSet`1<System.Int32> hashSet = new System.Collections.Generic.HashSet`1<System.Int32>()

		hashSet..ctor()
		ulong local4 = 0
		System.Int32 length = components.Length

		if (local4 >= length)
            goto INSN_1824F31CF
        endif
		ProjectM.DropTableComponent dropTableComponent = components[local4]
		ulong local8 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(dropTableComponent, local8) //(Object x, Object y)

		if (boolean != False)
            goto INSN_1824F31C6
        endif

		System.Boolean boolean2 = hashSet.Add()

		if (boolean2 != False)
            goto INSN_1824F31C6
        endif
		ProjectM.DropTriggerType dropTrigger = dropTableComponent.DropTrigger
		ulong local13 = 0

		System.String string = System.String.Format("Duplicate DropTableComponents on prefab with same DropTrigger type '{0}'. This is likely a mistake.", dropTrigger) //(String format, Object arg0)
		  = context.
		System.Int32 1 = 1

		ProjectM.ContentTesting.ContentIssue contentIssue = ProjectM.ContentTesting.ContentIssue.CreateError(1, string, local13) //(IssueCategory category, String title, Object asset)

		outIssues.Add(contentIssue) //(T item)

		INSN_1824F31C6:
		local4 += 1

		INSN_1824F31CF:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DropTableComponent
	System.Void .ctor()

		base..ctor()
		return


