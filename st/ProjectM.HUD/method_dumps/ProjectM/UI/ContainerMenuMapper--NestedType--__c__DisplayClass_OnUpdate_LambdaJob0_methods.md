Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ContainerMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.UI.ContainerMenu menu)
		ulong local3 = 0
		ulong local4 = 0
		//UNKNOWN CLASS OFFSET READ HERE

		Unity.Entities.EntityManager entityManager = .EntityManager
		ProjectM.UI.InventoryLocalizationKeys localizationKeys = menu.LocalizationKeys
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE

		.OnUpdateFromParent()
		//UNKNOWN CLASS OFFSET READ HERE

		.Clear()
		ulong local10 = 0
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE

		System.Boolean boolean = .TryGetHoveredEntry()

		if (boolean != False)
		    //UNKNOWN CLASS OFFSET READ HERE
		    //UNKNOWN CLASS OFFSET READ HERE
		    //UNKNOWN CLASS OFFSET READ HERE

		    System.Boolean boolean2 = .TryGetValue()

		    if (boolean2 != False)
		        ProjectM.UI.InventoryLocalizationKeys localizationKeys2 = menu.LocalizationKeys
		        //UNKNOWN CLASS OFFSET READ HERE
		        ulong local15 = 0
		        System.Int32 2 = 2

		        ProjectM.UI.InputContextsCollection.AddActionToCache()
		        ProjectM.UI.InventoryLocalizationKeys localizationKeys3 = menu.LocalizationKeys
		        //UNKNOWN CLASS OFFSET READ HERE
		        System.Int64 local18 = 0x80000000

		        ProjectM.UI.InputContextsCollection.AddActionToCache()

		        if ( > 1)
		            ProjectM.UI.InventoryLocalizationKeys localizationKeys4 = menu.LocalizationKeys
		            //UNKNOWN CLASS OFFSET READ HERE
		            System.Int64 local21 = 0x10000000

		            ProjectM.UI.InputContextsCollection.AddActionToCache()
		        endif
                
		        ulong local22 = 0

		        Unity.Entities.EntityManager entityManager2 = .EntityManager
		          = local22.
		        ulong local24 = 0

		        ..ctor(local22) //(T value)
		        //UNKNOWN CLASS OFFSET READ HERE

		        System.Nullable`1<ProjectM.UI.BloodPotionInfo> nullable = ProjectM.UI.GameplayHelper.TryGetBloodPotionInfo()
		          = nullable.
		        //UNKNOWN CLASS OFFSET READ HERE
		          = nullable.
		          = nullable.

		        UnityEngine.Vector3 position = .position
		          = position.
		        Unity.Entities.Entity localPlayerEntity = this.localPlayerEntity

		        ..ctor(localPlayerEntity) //(T value)
		          = localPlayerEntity.
		        ulong local31 = 0

		        ..ctor(localPlayerEntity) //(T value)
		        ulong local32 = 0
		        Unity.Entities.EntityDataAccess* local33 = entityManager2.m_EntityDataAccess

		        System.Boolean boolean3 = local15.SetTooltip()

		        Unity.Entities.EntityManager entityManager3 = .EntityManager
		        //UNKNOWN CLASS OFFSET READ HERE
		        //UNKNOWN CLASS OFFSET READ HERE

		        ProjectM.UI.GameplayHelper.GetSalvageInfo()
		        //UNKNOWN CLASS OFFSET READ HERE

		        if ( <= local4)
                    goto INSN_1805994A9
                endif
		        System.Boolean local40 = "{il2cpp field on {'constant1' (constant value of type Cpp2IL.Core.Analysis.ResultModels.StackPointer)}, offset 0x190}" == local4

		        INSN_1805994A9:

		        if ( != local4)
                    goto INSN_1805994B4
                endif

		        INSN_1805994B4:
		        //UNKNOWN CLASS OFFSET READ HERE
		          = entityManager3.
		          = entityManager3.

		        UnityEngine.Vector3 position2 = entityManager3.position
		        System.Single single = position2.z
		          = single.
		        Unity.Entities.Entity localPlayerEntity2 = this.localPlayerEntity

		        entityManager3..ctor(localPlayerEntity2) //(T value)
		          = localPlayerEntity2.

		        entityManager3..ctor(localPlayerEntity2) //(T value)
		        Unity.Entities.Entity localUserEntity = this.localUserEntity

		        entityManager3..ctor(localUserEntity) //(T value)

		        if (local40 == False)
                    goto INSN_18059959B
                endif
		        //UNKNOWN CLASS OFFSET READ HERE

		        INSN_18059959B:

		        if (local40 == False)
                    goto INSN_1805995E7
                endif
		        //UNKNOWN CLASS OFFSET READ HERE
		          = entityManager3.

		        System.String string = StunLocalization.Localization.Get()

		        INSN_1805995E7:
		        ulong local52 = 0

		        System.Boolean boolean4 = local4.SetTooltip()
		        local40 = boolean4
		    endif
            
		    //UNKNOWN CLASS OFFSET READ HERE
		      = boolean.
		    //UNKNOWN CLASS OFFSET READ HERE
		    //UNKNOWN CLASS OFFSET READ HERE

		    .RefreshEntries()

		    if (local10 != 0)
                goto INSN_180599752
            endif
		    //UNKNOWN CLASS OFFSET READ HERE
		    //UNKNOWN CLASS OFFSET READ HERE

		    [instruction error - managed method being called is null]

		    INSN_180599752:

		    Unity.Entities.EntityManager entityManager4 = .EntityManager
		    //UNKNOWN CLASS OFFSET READ HERE

		    System.Boolean boolean5 = .HasComponent<ProjectM.BurnContainer>()
		    this.hasBurnContainer = boolean5

		    if (boolean5 == False)
                goto INSN_180599C08
            endif
		    //UNKNOWN CLASS OFFSET READ HERE

		    System.Boolean boolean6 = UnityEngine.Object.op_Inequality()

		    if (boolean6 == False)
                goto INSN_180599C08
            endif

		    Unity.Entities.EntityManager entityManager5 = .EntityManager
		    //UNKNOWN CLASS OFFSET READ HERE

		    ProjectM.BurnContainer componentData = .GetComponentData<ProjectM.BurnContainer>()
		    ulong local64 = 0

		    Unity.Entities.EntityManager entityManager6 = .EntityManager
		    //UNKNOWN CLASS OFFSET READ HERE

		    ProjectM.Bonfire componentData2 = .GetComponentData<ProjectM.Bonfire>(local64) //(Entity entity)
		      = componentData2.
		    //UNKNOWN CLASS OFFSET READ HERE

		    UnityEngine.GameObject gameObject = .gameObject
		    System.Boolean local70 = componentData == 0

		    StunShared.UI.UIHelper.SetActive(gameObject, local70) //(GameObject gameObject, Boolean isActive)
		    //UNKNOWN CLASS OFFSET READ HERE

		    UnityEngine.GameObject gameObject2 = .gameObject

		    StunShared.UI.UIHelper.SetActive()
		    //UNKNOWN CLASS OFFSET READ HERE

		    UnityEngine.GameObject gameObject3 = .gameObject
		    ulong local77 = 0

		    if (componentData == 0)
                goto INSN_180599985
            endif

		    INSN_180599985:
		    ulong local78 = 0

		    StunShared.UI.UIHelper.SetActive(gameObject3, local4) //(GameObject gameObject, Boolean isActive)

		    if (componentData == 0)
                goto INSN_180599B34
            endif

		    if (constant156 <= local77)
                goto INSN_180599B34
            endif
		    //UNKNOWN CLASS OFFSET READ HERE
		      = local4.
		      = local78.
		      = gameObject3.
		      = gameObject3.

		    .Set(local4) //(LocalizationKey localizationKey)
		    //UNKNOWN CLASS OFFSET READ HERE
		      = gameObject3.
		    //UNKNOWN CLASS OFFSET READ HERE
		      = local4.
		     += 24
		    local4 += 80
		      =  * .

		    StunLocalization.LocalizedString localizedString = .BuildTimeString()
		    //UNKNOWN CLASS OFFSET READ HERE
		    ulong local81 = 0

		    .Set()

		    INSN_180599B34:
		    //UNKNOWN CLASS OFFSET READ HERE
		      = local81.
		      = localizedString.
		      = localizedString.

		    .Set()
		    //UNKNOWN CLASS OFFSET READ HERE
		    //UNKNOWN CLASS OFFSET READ HERE

		    .set_fillAmount()

		    INSN_180599C08:
		    //UNKNOWN CLASS OFFSET READ HERE

		    UnityEngine.GameObject gameObject4 = .gameObject
		    System.Boolean local87 = this.hasBurnContainer == local4

		    StunShared.UI.UIHelper.SetActive(gameObject4, local87) //(GameObject gameObject, Boolean isActive)
		    //UNKNOWN CLASS OFFSET READ HERE

		    UnityEngine.GameObject gameObject5 = .gameObject
		    System.Boolean hasBurnContainer = this.hasBurnContainer

		    StunShared.UI.UIHelper.SetActive(gameObject5, hasBurnContainer) //(GameObject gameObject, Boolean isActive)
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ContainerMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.UI.ContainerMenuMapper/<>c__DisplayClass23_0& displayClass)
		this.<>4__this = constant1
		Unity.Entities.Entity localPlayerEntity = displayClass.localPlayerEntity
		this.localPlayerEntity = localPlayerEntity
		Unity.Entities.Entity localUserEntity = displayClass.localUserEntity
		this.localUserEntity = localUserEntity
		System.Boolean hasBurnContainer = displayClass.hasBurnContainer
		this.hasBurnContainer = hasBurnContainer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ContainerMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.UI.ContainerMenuMapper/<>c__DisplayClass23_0& displayClass)
		displayClass.<>4__this = constant1
		Unity.Entities.Entity localPlayerEntity = this.localPlayerEntity
		displayClass.localPlayerEntity = localPlayerEntity
		Unity.Entities.Entity localUserEntity = this.localUserEntity
		displayClass.localUserEntity = localUserEntity
		System.Boolean hasBurnContainer = this.hasBurnContainer
		displayClass.hasBurnContainer = hasBurnContainer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ContainerMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void .cctor()
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.UI.ContainerMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ContainerMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)

		ProjectM.UI.ContainerMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.ContainerMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		[instruction error - managed method being called is null]

		ProjectM.UI.ContainerMenu containerMenu = .For(entity) //(Entity entity)

		ProjectM.UI.ContainerMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.ContainerMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_OnUpdate_LambdaJob0.OriginalLambdaBody()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ContainerMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 80 = 80
		ulong local4 = 0

		ProjectM.UI.ContainerMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_Entity/StructuralChangeRuntime runtime_entity = runtimes.runtime_entity
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.UI.ContainerMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ContainerMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.UI.ContainerMenuMapper componentSystem, ProjectM.UI.ContainerMenuMapper/<>c__DisplayClass23_0& displayClass)
		this.<>4__this = constant1
		Unity.Entities.Entity localPlayerEntity = displayClass.localPlayerEntity
		this.localPlayerEntity = localPlayerEntity
		Unity.Entities.Entity localUserEntity = displayClass.localUserEntity
		this.localUserEntity = localUserEntity
		System.Boolean hasBurnContainer = displayClass.hasBurnContainer
		this.hasBurnContainer = hasBurnContainer
		return


