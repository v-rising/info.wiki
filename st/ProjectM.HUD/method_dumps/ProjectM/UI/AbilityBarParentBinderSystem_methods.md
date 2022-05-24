Type: AbilityBarParentBinderSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AbilityBarParentBinderSystem
	System.Collections.Generic.List`1<ProjectM.UI.AbilityBarEntry/Data> get_Entries()
		System.Collections.Generic.List`1<ProjectM.UI.AbilityBarEntry/Data> Entries = this.<Entries>k__BackingField
		return Entries



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AbilityBarParentBinderSystem
	System.Void set_Entries(System.Collections.Generic.List`1<ProjectM.UI.AbilityBarEntry/Data> value)
		this.<Entries>k__BackingField = value



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AbilityBarParentBinderSystem
	System.Void OnCreate()
		System.Collections.Generic.List`1<ProjectM.UI.AbilityBarEntry/Data> list = new System.Collections.Generic.List`1<ProjectM.UI.AbilityBarEntry/Data>()

		list..ctor(8) //(Int32 capacity)
		this.<Entries>k__BackingField = list
		ulong local2 = 0
		System.Collections.Generic.List`1<ProjectM.UI.AbilityBarEntry/Data> Entries = this.<Entries>k__BackingField
		ulong local4 = 0

		Entries.Add(local4) //(T item)
		local2 += 1

		Unity.Entities.World world = base.World

		ProjectM.UI.UIDataSystem existingSystem = world.GetExistingSystem<ProjectM.UI.UIDataSystem>()
		this._UIDataSystem = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.PrefabCollectionSystem existingSystem2 = world2.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem2
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AbilityBarParentBinderSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		System.Int32 112 = 112
		ulong local3 = 0
		System.Collections.Generic.List`1<ProjectM.UI.AbilityBarEntry/Data> Entries = this.<Entries>k__BackingField
		ulong local5 = 0

		Entries.set_Item(local1, local5) //(Int32 index, T value)
		local1 += 1
		ulong local6 = 0
		System.Int32 2 = 2

		..ctor(2) //(Allocator allocator)
		ProjectM.UI.UIDataSystem _UIDataSystem = this._UIDataSystem

		if ( != local1)
		else
		    ulong local9 = 0
		endif
        

		Unity.Entities.EntityManager entityManager = base.EntityManager
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = _PrefabCollectionSystem._PrefabGuidToEntityMap
		ProjectM.InputFlag[] iNPUTS = ProjectM.UI.AbilityBarParent.INPUTS
		System.Int32 length = iNPUTS.Length

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		System.Int32 112 = 112

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		ulong local22 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled == False)
            goto INSN_180D75E07
        endif
		 += 8

		INSN_180D75E07:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UI.AbilityBarParentBinderSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.UI.AbilityBarParentBinderSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		ulong local27 = 0

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant45 != 0)
            goto INSN_180D760CF
        endif

		.WriteToDisplayClass()

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_180D76095
        endif

		T item = .Item
		  = .
		  = .

		Unity.Entities.EntityManager entityManager2 = .EntityManager

		ProjectM.PrefabGUID componentData = .GetComponentData<ProjectM.PrefabGUID>()
		System.Int32 local36 = componentData.GuidHash

		Unity.Entities.EntityManager entityManager3 = .EntityManager

		ProjectM.AbilityTooltipData componentData2 = Unity.Entities.EntityManagerManagedComponentExtensions.GetComponentData<ProjectM.AbilityTooltipData>()
		UnityEngine.Sprite icon = componentData2.Icon
		ulong local41 = 0
		ulong local42 = 0
		ProjectM.InputFlag[] iNPUTS2 = ProjectM.UI.AbilityBarParent.INPUTS
		ProjectM.InputFlag inputFlag = iNPUTS2[]

		.set_Item()
		local27 += 1

		System.Int32 length3 = .Length

		INSN_180D76095:

		.Dispose()
		return
		throw new System.NullReferenceException()

		INSN_180D760CF:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AbilityBarParentBinderSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AbilityBarParentBinderSystem
	System.Void OnCreateForCompiler()

		base..ctor()

		Unity.Entities.EntityQuery entityQuery = ProjectM.UI.AbilityBarParentBinderSystem.<>GetEntityQuery_ForOnUpdate_LambdaJob0_From()
		this.<>OnUpdate_LambdaJob0_entityQuery = constant8
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local6 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local6, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.AbilityBarParentBinderSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.UI.AbilityBarParentBinderSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.UI.AbilityBarParentBinderSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local10 = 0
		ulong local11 = 0
		System.Int32 constant18 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant18' (constant value of type System.UInt16)}, local10, local11) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AbilityBarParentBinderSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalControlled>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.AbilityGroupSlotBuffer>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbilityBar_Shared>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbilityBar_Client>()
		local4[3] = componentType4
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant34
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AbilityBarParentBinderSystem
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_000001BC$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


