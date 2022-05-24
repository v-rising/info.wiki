Type: <>c__DisplayClass_OnUpdate_LambdaJob1


	Generated Pseudocode:

	Declaring Type: ProjectM.SetupServerSettings/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void OriginalLambdaBody(ProjectM.RegisterPrefab& registerPrefab)
		ulong local2 = 0
		ulong local3 = 0

		if ( == 1)
		    ProjectM.SetupServerSettings <>4__this = this.<>4__this

		    Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		    System.Boolean boolean = <>4__this.HasComponent<ProjectM.Shared.Relic>()

		    if (boolean != False)

		        if (this.isClient != local3)
		            ProjectM.SetupServerSettings <>4__this2 = this.<>4__this

		            Unity.Entities.EntityManager entityManager2 = <>4__this2.EntityManager

		            System.Boolean boolean2 = <>4__this2.HasComponent<ProjectM.MapIcon_Client>()

		            if (boolean2 != False)
		                ProjectM.SetupServerSettings <>4__this3 = this.<>4__this

		                Unity.Entities.EntityManager entityManager3 = <>4__this3.EntityManager

		                System.Boolean boolean3 = <>4__this3.RemoveComponent<ProjectM.MapIcon_Client>()
		            else
		                ProjectM.SetupServerSettings <>4__this4 = this.<>4__this

		                Unity.Entities.EntityManager entityManager4 = <>4__this4.EntityManager

		                System.Boolean boolean4 = <>4__this4.HasComponent<ProjectM.MapIcon_Server>()

		                if (boolean4 != False)
		                    ProjectM.SetupServerSettings <>4__this5 = this.<>4__this

		                    Unity.Entities.EntityManager entityManager5 = <>4__this5.EntityManager

		                    System.Boolean boolean5 = <>4__this5.RemoveComponent<ProjectM.MapIcon_Server>()
		                endif
                        
		                ProjectM.SetupServerSettings <>4__this6 = this.<>4__this

		                Unity.Entities.EntityManager entityManager6 = <>4__this6.EntityManager

		                ProjectM.PrefabGUID componentData = <>4__this6.GetComponentData<ProjectM.PrefabGUID>()
		                Unity.Collections.NativeList`1<ProjectM.PrefabGUID> refinementstationRecipes = this.refinementstationRecipes
		                System.Int32 local29 = componentData.GuidHash
		                System.Int32 local30 = componentData.GuidHash

		                System.Boolean boolean6 = Unity.Collections.NativeArrayExtensions.Contains<ProjectM.PrefabGUID, ProjectM.PrefabGUID>()
		                System.Int64 local33 = 0x38000000

		                if (boolean6 == False)
                            goto INSN_1808C93AF
                        endif
		                ProjectM.SetupServerSettings <>4__this7 = this.<>4__this

		                Unity.Entities.EntityManager entityManager7 = <>4__this7.EntityManager

		                System.Boolean boolean7 = EntityManagerExtensions.TryGetBuffer<ProjectM.RecipeRequirementBuffer>()

		                if (boolean7 == False)
                            goto INSN_1808C93AF
                        endif

		                System.Int32 length = .Length

		                if (length <= 0)
                            goto INSN_1808C93AF
                        endif

		                ProjectM.RecipeRequirementBuffer item = .Item

		                if (item != 1)
                            goto INSN_1808C92EB
                        endif
		                  = this.
		                local33 += TryGetBuffer

		                if (TryGetBuffer != 0)
                            goto INSN_1808C9392
                        endif

		                INSN_1808C92EB:
		                  = this.
		                local33 += TryGetBuffer
		                  = refinementstationRecipes * .

		                .set_Item(local3, local33) //(Int32 index, T value)

		                INSN_1808C9392:
		                local3 += 1

		                System.Int32 length2 = .Length

		                INSN_1808C93AF:
		                Unity.Collections.NativeList`1<ProjectM.PrefabGUID> workstationRecipes = this.workstationRecipes

		                System.Boolean boolean8 = Unity.Collections.NativeArrayExtensions.Contains<ProjectM.PrefabGUID, ProjectM.PrefabGUID>()

		                if (boolean8 == False)
                            goto INSN_1808C959F
                        endif
		                ProjectM.SetupServerSettings <>4__this8 = this.<>4__this

		                Unity.Entities.EntityManager entityManager8 = <>4__this8.EntityManager

		                System.Boolean boolean9 = EntityManagerExtensions.TryGetBuffer<ProjectM.RecipeRequirementBuffer>()

		                if (boolean9 == False)
                            goto INSN_1808C959F
                        endif

		                System.Int32 length3 = .Length

		                if (length3 <= 0)
                            goto INSN_1808C959F
                        endif

		                ProjectM.RecipeRequirementBuffer item2 = .Item

		                if (item2 != 1)
                            goto INSN_1808C94DB
                        endif
		                  = this.
		                local33 += TryGetBuffer

		                if (TryGetBuffer != 0)
                            goto INSN_1808C9582
                        endif

		                INSN_1808C94DB:
		                  = this.
		                local33 += TryGetBuffer
		                  = workstationRecipes * .

		                .set_Item(local3, local33) //(Int32 index, T value)

		                INSN_1808C9582:
		                local3 += 1

		                System.Int32 length4 = .Length

		                INSN_1808C959F:
		                ProjectM.SetupServerSettings <>4__this9 = this.<>4__this

		                Unity.Entities.EntityManager entityManager9 = <>4__this9.EntityManager

		                System.Boolean boolean10 = EntityManagerExtensions.TryGetComponentData<ProjectM.Shared.Durability>()

		                if (boolean10 == False)
                            goto INSN_1808C9696
                        endif

		                System.Boolean boolean11 = .ContainsKey(local30) //(TKey key)

		                if (boolean11 == False)
                            goto INSN_1808C9696
                        endif

		                Unity.Collections.NativeMultiHashMap`2/Enumerator<TKey,TValue> valuesForKey = .GetValuesForKey()
		                  = valuesForKey.

		                System.Boolean boolean12 = .MoveNext()
		                ProjectM.SetupServerSettings <>4__this10 = this.<>4__this

		                Unity.Entities.EntityManager entityManager10 = <>4__this10.EntityManager

		                <>4__this10.SetComponentData<ProjectM.Shared.Durability>()

		                INSN_1808C9696:
		                ProjectM.SetupServerSettings <>4__this11 = this.<>4__this

		                Unity.Entities.EntityManager entityManager11 = <>4__this11.EntityManager

		                System.Boolean boolean13 = EntityManagerExtensions.TryGetComponentData<ProjectM.Shared.Salvageable>()

		                if (boolean13 == False)
                            goto INSN_1808C9784
                        endif

		                System.Boolean boolean14 = .ContainsKey(local30) //(TKey key)

		                if (boolean14 == False)
                            goto INSN_1808C9784
                        endif

		                Unity.Collections.NativeMultiHashMap`2/Enumerator<TKey,TValue> valuesForKey2 = .GetValuesForKey()
		                  = valuesForKey2.

		                System.Boolean boolean15 = .MoveNext()
		                ProjectM.SetupServerSettings <>4__this12 = this.<>4__this

		                Unity.Entities.EntityManager entityManager12 = <>4__this12.EntityManager

		                <>4__this12.SetComponentData<ProjectM.Shared.Salvageable>()

		                INSN_1808C9784:
		                ProjectM.SetupServerSettings <>4__this13 = this.<>4__this

		                Unity.Entities.EntityManager entityManager13 = <>4__this13.EntityManager

		                System.Boolean boolean16 = EntityManagerExtensions.TryGetBuffer<ProjectM.TechItemRequirementBuffer>()

		                if (boolean16 == False)
                            goto INSN_1808C994F
                        endif

		                System.Int32 length5 = .Length

		                if (length5 <= 0)
                            goto INSN_1808C994F
                        endif

		                ProjectM.TechItemRequirementBuffer item3 = .Item

		                if (item3 != 1)
                            goto INSN_1808C988B
                        endif
		                  = this.
		                local33 += TryGetBuffer

		                if (TryGetBuffer != 0)
                            goto INSN_1808C9932
                        endif

		                INSN_1808C988B:
		                  = this.
		                local33 += TryGetBuffer
		                  =  * .

		                .set_Item(local3, local33) //(Int32 index, T value)

		                INSN_1808C9932:
		                local3 += 1

		                System.Int32 length6 = .Length

		                INSN_1808C994F:
		                ProjectM.SetupServerSettings <>4__this14 = this.<>4__this

		                Unity.Entities.EntityManager entityManager14 = <>4__this14.EntityManager

		                System.Boolean boolean17 = EntityManagerExtensions.TryGetComponentData<ProjectM.TechData>()

		                if (boolean17 == False)
                            goto INSN_1808C9A4F
                        endif
		                  = this.
		                local33 += constant29
		                ProjectM.SetupServerSettings <>4__this15 = this.<>4__this
		                  = local2 * .

		                Unity.Entities.EntityManager entityManager15 = <>4__this15.EntityManager

		                <>4__this15.SetComponentData<ProjectM.TechData>()

		                INSN_1808C9A4F:
		                return
		                throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SetupServerSettings/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ReadFromDisplayClass(ProjectM.SetupServerSettings/<>c__DisplayClass2_0& displayClass)
		this.<>4__this = constant4
		System.Boolean isClient = displayClass.isClient
		this.isClient = isClient
		Unity.Collections.NativeList`1<ProjectM.PrefabGUID> refinementstationRecipes = displayClass.refinementstationRecipes
		this.refinementstationRecipes = refinementstationRecipes
		Unity.Collections.NativeList`1<ProjectM.PrefabGUID> workstationRecipes = displayClass.workstationRecipes
		this.workstationRecipes = workstationRecipes
		Unity.Collections.NativeMultiHashMap`2<ProjectM.PrefabGUID,ProjectM.PrefabGUID> itemToRecipeMap = displayClass.itemToRecipeMap
		this.itemToRecipeMap = itemToRecipeMap
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SetupServerSettings/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void WriteToDisplayClass(ProjectM.SetupServerSettings/<>c__DisplayClass2_0& displayClass)
		ProjectM.SetupServerSettings <>4__this = this.<>4__this
		displayClass.<>4__this = <>4__this
		System.Boolean isClient = this.isClient
		displayClass.isClient = isClient
		Unity.Collections.NativeList`1<ProjectM.PrefabGUID> refinementstationRecipes = this.refinementstationRecipes
		displayClass.refinementstationRecipes = refinementstationRecipes
		Unity.Collections.NativeList`1<ProjectM.PrefabGUID> workstationRecipes = this.workstationRecipes
		displayClass.workstationRecipes = workstationRecipes
		Unity.Collections.NativeMultiHashMap`2<ProjectM.PrefabGUID,ProjectM.PrefabGUID> itemToRecipeMap = this.itemToRecipeMap
		displayClass.itemToRecipeMap = itemToRecipeMap
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SetupServerSettings/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void .cctor()

		if (constant1 == 0)
		endif
        
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate performLambdaDelegate = new Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate()
		ulong local2 = 0

		performLambdaDelegate..ctor(local2, {'PerformLambda' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.SetupServerSettings/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1._performLambdaDelegate = performLambdaDelegate



	Generated Pseudocode:

	Declaring Type: ProjectM.SetupServerSettings/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void PerformLambda(System.Void* jobStructPtr, System.Void* runtimesPtr, Unity.Entities.Entity entity)

		ProjectM.SetupServerSettings/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes runtimes = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.SetupServerSettings/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes>(runtimesPtr) //(Void* ptr)

		T t = .For()
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .
		  = .

		ProjectM.SetupServerSettings/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1 <>c__DisplayClass_OnUpdate_LambdaJob1 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.SetupServerSettings/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1>(jobStructPtr) //(Void* ptr)

		<>c__DisplayClass_OnUpdate_LambdaJob1.OriginalLambdaBody()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SetupServerSettings/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void Execute(Unity.Entities.ComponentSystemBase componentSystem, Unity.Entities.EntityQuery query)
		System.Int32 80 = 80
		ulong local4 = 0

		ProjectM.SetupServerSettings/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteWithStructuralChanges()
		  = runtimes.
		  = runtimes.
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/StructuralChangeRuntime<ProjectM.RegisterPrefab> runtime_registerPrefab = runtimes.runtime_registerPrefab
		this._runtimes = local7
		Unity.Entities.CodeGeneratedJobForEach.StructuralChangeEntityProvider/PerformLambdaDelegate _performLambdaDelegate = ProjectM.SetupServerSettings/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1._performLambdaDelegate

		.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SetupServerSettings/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ScheduleTimeInitialize(ProjectM.SetupServerSettings componentSystem, ProjectM.SetupServerSettings/<>c__DisplayClass2_0& displayClass)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)
		return


