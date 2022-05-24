Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkInterpolationSystem_Client/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Unity.Transforms.Translation& translation, ProjectM.LastTranslation& lastTranslation, Unity.Transforms.Rotation& rotation, ProjectM.Velocity& velocity, ProjectM.EntityInput& entityInput, ProjectM.Network.NetworkInterpolated_Client& client, ProjectM.Network.NetworkInterpolated_Shared& shared)
		ulong local9 = 0

		System.Boolean boolean = .HasComponent(entity) //(Entity entity)

		if (boolean == False)

		    System.Boolean boolean2 = .HasComponent(entity) //(Entity entity)

		    if (boolean2 != False)

		        ProjectM.IsSpellControlled item = .Item
		        ProjectM.ModifiableBool local14 = item.Value

		        System.Boolean boolean3 = ProjectM.ModifiableBool.op_Implicit(local14) //(ModifiableBool e)

		        if (boolean3 != False)
		              = translation.
		              = translation.

		            ProjectM.IsSpellControlled item2 = .Item
		              = item2.
		        else

		            if (boolean3 > False)
		                  = translation.

		                System.Boolean boolean4 = .HasComponent()
		                  = boolean4.
		                translation. = 0
		                  = lastTranslation.

		                System.Boolean boolean5 = .HasComponent()
		                  = boolean5.
		                lastTranslation. = 0

		                System.Boolean boolean6 = .HasComponent()
		                  = boolean6.

		                ProjectM.MoveVelocity item3 = .Item

		                .set_Item()
		            else
		                System.Boolean local26 = boolean2 == False

		                if (local26 != False)
		                      = translation.
		                endif
                        

		                System.Boolean boolean7 = .HasComponent(entity) //(Entity entity)

		                if (boolean7 != False)
                            goto INSN_182034A5F
                        endif

		                ProjectM.MoveVelocity item4 = .Item

		                ProjectM.Network.NetworkInterpolationSystem_Client.DoInterpolation()

		                if (boolean7 <= False)
                            goto INSN_182034A18
                        endif

		                ProjectM.Network.NetworkInterpolationSystem_Client.GotNewRemoteClientCommand()

		                INSN_182034A18:

		                .set_Item(entity, item4) //(Entity entity, T value)
		            endif
                    
		        endif
                
		        return

		        INSN_182034A5F:
		    endif
            

		    System.Boolean boolean8 = .HasComponent()
		      = boolean8.
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkInterpolationSystem_Client/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Network.NetworkInterpolationSystem_Client/<>c__DisplayClass0_0& displayClass)
		System.Double currentTime = displayClass.currentTime
		this.currentTime = currentTime
		System.Boolean disableNetworkInterpolation = displayClass.disableNetworkInterpolation
		this.disableNetworkInterpolation = disableNetworkInterpolation
		System.Single deltaTime = displayClass.deltaTime
		this.deltaTime = deltaTime
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkInterpolationSystem_Client/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Network.NetworkInterpolationSystem_Client/<>c__DisplayClass0_0& displayClass)
		displayClass.currentTime = constant1
		System.Boolean disableNetworkInterpolation = this.disableNetworkInterpolation
		displayClass.disableNetworkInterpolation = disableNetworkInterpolation
		System.Single deltaTime = this.deltaTime
		displayClass.deltaTime = deltaTime
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkInterpolationSystem_Client/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.Network.NetworkInterpolationSystem_Client/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.LastTranslation> runtime_lastTranslation = runtimes.runtime_lastTranslation
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.Velocity> runtime_velocity = runtimes.runtime_velocity
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.Network.NetworkInterpolated_Client> runtime_client = runtimes.runtime_client
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkInterpolationSystem_Client/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Network.NetworkInterpolationSystem_Client/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)

		    ProjectM.LastTranslation lastTranslation = .For(local5) //(Int32 i)

		    Unity.Transforms.Rotation rotation = .For(local5) //(Int32 i)

		    ProjectM.Velocity velocity = .For(local5) //(Int32 i)

		    ProjectM.EntityInput entityInput = .For(local5) //(Int32 i)

		    ProjectM.Network.NetworkInterpolated_Client networkInterpolated_Client = .For(local5) //(Int32 i)

		    ProjectM.Network.NetworkInterpolated_Shared networkInterpolated_Shared = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkInterpolationSystem_Client/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Network.NetworkInterpolationSystem_Client componentSystem, ProjectM.Network.NetworkInterpolationSystem_Client/<>c__DisplayClass0_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(NetworkInterpolationSystem_Client componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass0_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Dead> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Dead>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Dead_0 = constant15
		this._ComponentDataFromEntity_Dead_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.IsSpellControlled> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.IsSpellControlled>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_IsSpellControlled_1 = constant18
		this._ComponentDataFromEntity_IsSpellControlled_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.MoveVelocity> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.MoveVelocity>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_MoveVelocity_2 = constant22
		this._ComponentDataFromEntity_MoveVelocity_2.m_Cache = m_Cache3

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.LocalControlled> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.Network.LocalControlled>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache
		this._ComponentDataFromEntity_LocalControlled_3 = constant24
		this._ComponentDataFromEntity_LocalControlled_3.m_Cache = m_Cache4
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkInterpolationSystem_Client/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Network.NetworkInterpolationSystem_Client/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.Network.RunWithoutJobSystem_00002A34$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.NetworkInterpolationSystem_Client/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Network.NetworkInterpolationSystem_Client/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Network.NetworkInterpolationSystem_Client/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Network.NetworkInterpolationSystem_Client/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


