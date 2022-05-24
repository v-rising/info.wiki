Type: SpawnPrefabOnCastComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnPrefabOnCastComponent
	ProjectM.ContentTesting.TestGroupFlags get_TestGroups()
		return 4



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnPrefabOnCastComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local4 = 0
		ProjectM.PrefabGuidComponent spawnPrefab = this.SpawnPrefab
		ulong local7 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(spawnPrefab, local7) //(Object x, Object y)

		if (boolean == False)
		    ProjectM.PrefabGuidComponent spawnPrefab2 = this.SpawnPrefab

		    System.Int32 guidHash = spawnPrefab2.GuidHash

		    if (guidHash == 0)

		        Unity.Entities.EntityManager/EntityManagerDebug debug = .Debug

		        System.String entityInfo = debug.GetEntityInfo(entity) //(Entity entity)

		        System.String string = System.String.Concat("Guid hash is 0 for ", entityInfo) //(String str0, String str1)

		        UnityEngine.Debug.LogError(string, this) //(Object message, Object context)
		    endif
            
		    ProjectM.GameplayConditionGroupData_Editor_Parent hoverCondition = this.HoverCondition

		    System.Int32 int32 = hoverCondition.Convert()

		    System.Boolean boolean2 = .HasComponent<ProjectM.AbilitySpawnPrefabOnCast>(entity) //(Entity entity)

		    if (boolean2 == False)
                goto INSN_1822BCA1F
            endif

		    Unity.Entities.DynamicBuffer`1<ProjectM.AbilitySpawnPrefabOnCast> buffer = .GetBuffer<ProjectM.AbilitySpawnPrefabOnCast>()

		    INSN_1822BCA1F:

		    Unity.Entities.DynamicBuffer`1<ProjectM.AbilitySpawnPrefabOnCast> dynamicBuffer = .AddBuffer<ProjectM.AbilitySpawnPrefabOnCast>()
		    ProjectM.AbilitySpawnTarget target = this.Target

		    System.Int32 int322 = .Add()
		    return
		endif
        

		UnityEngine.GameObject gameObject = base.gameObject

		System.String name = gameObject.name

		System.String string2 = System.String.Concat("SpawnPrefab is missing for component: SpawnPrefabOnCastComponent on ", name) //(String str0, String str1)

		UnityEngine.GameObject gameObject2 = base.gameObject

		UnityEngine.Debug.LogError(string2, gameObject2) //(Object message, Object context)
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnPrefabOnCastComponent
	System.Void Test(ProjectM.ContentTesting.TestContext`1<UnityEngine.GameObject> context, System.Collections.Generic.List`1<ProjectM.ContentTesting.ContentIssue> outIssues)
		  = context.
		ulong local3 = 0

		System.Boolean boolean = .TryGetComponent<ProjectM.SpawnPrefabOnCastComponent>(local3) //(T& component)

		if (boolean != False)
		      = local3.

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality()

		    if (boolean2 != False)
                goto INSN_1822BCC80
            endif
		      = local3.

		    System.Boolean boolean3 = .TryGetComponent<ProjectM.PrefabGuidComponent>(local3) //(T& component)

		    if (boolean3 != False)
                goto INSN_1822BCC62
            endif
		      = context.
		    System.Int32 17 = 17

		    ProjectM.ContentTesting.ContentIssue contentIssue = ProjectM.ContentTesting.ContentIssue.CreateError()

		    outIssues.Add(contentIssue) //(T item)
		endif
        
		return

		INSN_1822BCC62:

		System.Boolean isAbstractBasePrefab = local3.IsAbstractBasePrefab

		if (isAbstractBasePrefab != False)

		    INSN_1822BCC80:
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnPrefabOnCastComponent
	System.Void .ctor()

		base..ctor()
		return


