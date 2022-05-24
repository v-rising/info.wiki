Type: InteractableComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.InteractableComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local5 = 0
		ulong local6 = 0

		Unity.Entities.DynamicBuffer`1<ProjectM.InteractAbilityBuffer> dynamicBuffer = .AddBuffer<ProjectM.InteractAbilityBuffer>()
		ProjectM.InteractableComponent/InteractableAbilitiesArray interactAbilities = this.InteractAbilities
		System.Func`2<ProjectM.InteractAbility_Editor,System.Int32> <>9__11_0 = ProjectM.InteractableComponent/<>c.<>9__11_0

		if (<>9__11_0 == 0)
		    ProjectM.InteractableComponent/<>c <>c = ProjectM.InteractableComponent/<>c.<>9
		    System.Func`2<ProjectM.InteractAbility_Editor,System.Int32> func = new System.Func`2<ProjectM.InteractAbility_Editor,System.Int32>()

		    func..ctor(<>c, {'<Convert>b__11_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		     += 8
		    ProjectM.InteractableComponent/<>c.<>9 = func
		endif
        

		System.Linq.IOrderedEnumerable`1<ProjectM.InteractAbility_Editor> iOrderedEnumerable = System.Linq.Enumerable.OrderByDescending<ProjectM.InteractAbility_Editor, System.Int32>(interactAbilities, <>9__11_0) //(IEnumerable`1 source, Func`2 keySelector)

		if (local6 >= local13)
            goto INSN_184AD7D4E
        endif
		local6 += local6

		if (local6 == local13)
            goto INSN_184AD7F2D
        endif
		local6 += 1

		INSN_184AD7D4E:
		  = local6.

		if (local6 < local15)
		    local6 += local6
		    local6 += 1
		endif
        
		  = local6.

		if (local6 == 0)
            goto INSN_184AD7F7B
        endif

		if (local6 >= local17)
            goto INSN_184AD7E1B
        endif
		local6 += local6

		if (local6 == local17)
            goto INSN_184AD7F61
        endif
		local6 += 1

		INSN_184AD7E1B:
		  = local6.
		  = local6.

		System.Boolean boolean = UnityEngine.Object.op_Equality()

		if (boolean == False)
		endwhile
        
		goto INSN_184AD81E2
        

		[instruction error - managed method being called is null]

		System.Int32 int32 = .Convert()

		Unity.Entities.DynamicBuffer`1<ProjectM.InteractAbilityBuffer> buffer = .GetBuffer<ProjectM.InteractAbilityBuffer>()

		System.Int32 int322 = .Add()

		INSN_184AD7F2D:
		 += constant72
		int322 += 312
		int322 += constant51
		 += constant72
		int322 += 312
		int322 += constant51

		INSN_184AD7F61:
		 += constant72
		int322 += 312
		int322 += constant51

		INSN_184AD7F7B:
		ulong local33 = 0

		if (local6 == 0)
            goto INSN_184AD7FFE
        endif

		if (local33 >= local34)
            goto INSN_184AD7FE7
        endif
		local33 += local33
		local33 += 1

		INSN_184AD7FE7:
		  = local33.

		INSN_184AD7FFE:

		if (local32 != 0)
            goto INSN_184AD81E8
        endif
		 += IDisposable
		local33 += 312
		local33 += constant78

		System.Boolean boolean2 = .AddComponentData<ProjectM.InteractedUpon>()

		ProjectM.SequenceGUID sequenceGUID = .Convert()
		System.Int32 local40 = sequenceGUID.GuidHash
		ulong local41 = 0

		[instruction error - managed method being called is null]
		System.Int32 local43 = sequenceGUID.GuidHash

		[instruction error - managed method being called is null]

		if (sequenceGUID == 0)
            goto INSN_184AD80E4
        endif

		System.Boolean boolean3 = .AddComponentData<ProjectM.InteractableSequence>()

		INSN_184AD80E4:

		ProjectM.SequenceGUID sequenceGUID2 = .Convert()

		System.Boolean boolean4 = .AddComponentData<ProjectM.Interactable>()

		ProjectM.SequenceGUID sequenceGUID3 = .Convert()
		System.Int32 local50 = sequenceGUID3.GuidHash
		ulong local51 = 0

		[instruction error - managed method being called is null]
		System.Int32 local53 = sequenceGUID3.GuidHash

		[instruction error - managed method being called is null]

		if (sequenceGUID3 == 0)
            goto INSN_184AD81BE
        endif

		System.Boolean boolean5 = .AddComponentData<ProjectM.EndInteractableSequence>()

		INSN_184AD81BE:
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_184AD81E2:
		throw new System.NullReferenceException()

		INSN_184AD81E8:



	Generated Pseudocode:

	Declaring Type: ProjectM.InteractableComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		ProjectM.InventoryComponent component = base.GetComponent<ProjectM.InventoryComponent>()
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(component, local4) //(Object x, Object y)

		if (boolean != False)

		    syncedCollection.Include<ProjectM.InventoryBuffer>(this) //(StunlockBehaviour componentSource)
		endif
        

		syncedCollection.Include<ProjectM.InteractedUpon>(this) //(StunlockBehaviour componentSource)

		syncedCollection.Include<Unity.Transforms.Translation>(this) //(StunlockBehaviour componentSource)

		syncedCollection.Include<Unity.Transforms.Rotation>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.InteractableComponent
	System.Void .ctor()
		this.Importance = 1

		base..ctor()
		return


