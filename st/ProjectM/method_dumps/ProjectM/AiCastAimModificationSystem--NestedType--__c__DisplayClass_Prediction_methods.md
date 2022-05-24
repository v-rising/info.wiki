Type: <>c__DisplayClass_Prediction


	Generated Pseudocode:

	Declaring Type: ProjectM.AiCastAimModificationSystem/ProjectM.<>c__DisplayClass_Prediction
	System.Void OriginalLambdaBody(ProjectM.EntityInput& entityInput, Unity.Transforms.Translation& translation, ProjectM.AiMove_Server& aiMoveServer, ProjectM.AbilityBar_Shared& abilityBarShared)
		ulong local5 = 0
		ulong local6 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (local5 == 0)

		    if (aiMoveServer.TargettingMode == constant23)
		        Unity.Entities.Entity targetEntity_Ability = aiMoveServer.TargetEntity_Ability

		        [instruction error - managed method being called is null]
		          = this.
		          = local5.

		        System.Boolean boolean = ProjectM.AiUtility.TryGetTargetPositionFromNetworkedEntity()

		        if (boolean != False)
		            Unity.Entities.Entity targetEntity_Ability2 = aiMoveServer.TargetEntity_Ability

		            System.Boolean boolean2 = .HasComponent(targetEntity_Ability2) //(Entity entity)

		            if (boolean2 != False)

		                System.Boolean boolean3 = .HasComponent(targetEntity_Ability) //(Entity entity)

		                if (boolean3 != False)

		                    ProjectM.AbilityAimPrediction item = .Item

		                    T item2 = .Item
		                      = .
		                      =  * .

		                    System.Boolean boolean4 = .HasComponent(targetEntity_Ability) //(Entity entity)

		                    if (boolean4 != False)

		                        Unity.Entities.DynamicBuffer`1<T> item3 = .Item
		                        ulong local20 = 0

		                        System.Int32 length = .Length

		                        if (length > 0)

		                            T item4 = .Item

		                            Unity.Entities.Entity item5 = .Item

		                            ProjectM.LifeTime item6 = .Item

		                            System.Boolean boolean5 = .HasComponent(item5) //(Entity entity)

		                            if (boolean5 == False)

		                                System.Boolean boolean6 = .HasComponent(item5) //(Entity entity)

		                                if (boolean6 == False)

		                                    System.Boolean boolean7 = .HasComponent(item5) //(Entity entity)

		                                    if (boolean7 == False)
		                                        local20 += 1

		                                        System.Int32 length2 = .Length
		                                    else

		                                        T item7 = .Item
		                                          = .
		                                          = .
		                                          = translation.

		                                        System.Single single = Unity.Mathematics.math.distance()

		                                        if (local20 != length2)
		                                        endif
                                                
		                                          = translation.
		                                          = .
		                                        Unity.Mathematics.float2 zero = Unity.Mathematics.float2.zero

		                                        Unity.Mathematics.float2 float2 = ProjectM.AimPrediction.FirstOrderIntercept()
		                                    else

		                                        T item8 = .Item
		                                          = .
		                                    else

		                                        T item9 = .Item
		                                    endif
                                            
		                                      = translation.
		                                      = .
		                                    Unity.Mathematics.float2 zero2 = Unity.Mathematics.float2.zero

		                                    Unity.Mathematics.float2 float22 = ProjectM.AimPrediction.FirstOrderIntercept()
		                                endif
                                        
		                            endif
                                    
		                        endif
                                
		                          = translation.
		                          = translation.

		                        ProjectM.AiUtility.SetAimInputs()
		                    endif
                            
		                endif
                        
		            endif
                    
		            return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiCastAimModificationSystem/ProjectM.<>c__DisplayClass_Prediction
	System.Void ReadFromDisplayClass(ProjectM.AiCastAimModificationSystem/<>c__DisplayClass2_0& displayClass)
		  = displayClass.
		this.getTranslation = constant1
		Unity.Entities.BufferFromEntity`1<ProjectM.AbilitySpawnPrefabOnCast> abilitySpawnPrefabOnCastBuffer = displayClass.abilitySpawnPrefabOnCastBuffer
		this. = 
		  = displayClass.
		this.abilitySpawnPrefabOnCastBuffer = abilitySpawnPrefabOnCastBuffer
		this. = 
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = displayClass.prefabLookupMap
		this.prefabLookupMap = prefabLookupMap
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiCastAimModificationSystem/ProjectM.<>c__DisplayClass_Prediction
	System.Void WriteToDisplayClass(ProjectM.AiCastAimModificationSystem/<>c__DisplayClass2_0& displayClass)
		  = this.
		displayClass.getTranslation = constant1
		Unity.Entities.BufferFromEntity`1<ProjectM.AbilitySpawnPrefabOnCast> abilitySpawnPrefabOnCastBuffer = this.abilitySpawnPrefabOnCastBuffer
		displayClass. = 
		  = this.
		displayClass.abilitySpawnPrefabOnCastBuffer = abilitySpawnPrefabOnCastBuffer
		displayClass. = 
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = this.prefabLookupMap
		displayClass.prefabLookupMap = prefabLookupMap
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiCastAimModificationSystem/ProjectM.<>c__DisplayClass_Prediction
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.AiCastAimModificationSystem/ProjectM.<>c__DisplayClass_Prediction/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.AiMove_Server> runtime_aiMoveServer = runtimes.runtime_aiMoveServer
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiCastAimModificationSystem/ProjectM.<>c__DisplayClass_Prediction
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.AiCastAimModificationSystem/ProjectM.<>c__DisplayClass_Prediction/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.EntityInput entityInput = runtimes.For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)

		    ProjectM.AiMove_Server aiMove_Server = .For(local5) //(Int32 i)

		    ProjectM.AbilityBar_Shared abilityBar_Shared = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiCastAimModificationSystem/ProjectM.<>c__DisplayClass_Prediction
	System.Void ScheduleTimeInitialize(ProjectM.AiCastAimModificationSystem componentSystem, ProjectM.AiCastAimModificationSystem/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(AiCastAimModificationSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Velocity> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Velocity>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Velocity_0 = constant17
		this._ComponentDataFromEntity_Velocity_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityAimPrediction> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.AbilityAimPrediction>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_AbilityAimPrediction_1 = constant21
		this._ComponentDataFromEntity_AbilityAimPrediction_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.LifeTime> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.LifeTime>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_LifeTime_2 = constant25
		this._ComponentDataFromEntity_LifeTime_2.m_Cache = m_Cache3

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Projectile> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.Projectile>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache
		this._ComponentDataFromEntity_Projectile_3 = constant29
		this._ComponentDataFromEntity_Projectile_3.m_Cache = m_Cache4

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Dash> componentDataFromEntity5 = .GetComponentDataFromEntity<ProjectM.Dash>()
		Unity.Entities.LookupCache m_Cache5 = componentDataFromEntity5.m_Cache
		this._ComponentDataFromEntity_Dash_4 = constant33
		this._ComponentDataFromEntity_Dash_4.m_Cache = m_Cache5

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TargetAoE> componentDataFromEntity6 = .GetComponentDataFromEntity<ProjectM.TargetAoE>()
		Unity.Entities.LookupCache m_Cache6 = componentDataFromEntity6.m_Cache
		this._ComponentDataFromEntity_TargetAoE_5 = constant35
		this._ComponentDataFromEntity_TargetAoE_5.m_Cache = m_Cache6
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AiCastAimModificationSystem/ProjectM.<>c__DisplayClass_Prediction
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.AiCastAimModificationSystem/ProjectM.<>c__DisplayClass_Prediction/ProjectM.RunWithoutJobSystem_00001472$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiCastAimModificationSystem/ProjectM.<>c__DisplayClass_Prediction
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.AiCastAimModificationSystem/ProjectM.<>c__DisplayClass_Prediction <>c__DisplayClass_Prediction = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.AiCastAimModificationSystem/ProjectM.<>c__DisplayClass_Prediction>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.AiCastAimModificationSystem/ProjectM.<>c__DisplayClass_Prediction>()
		return


