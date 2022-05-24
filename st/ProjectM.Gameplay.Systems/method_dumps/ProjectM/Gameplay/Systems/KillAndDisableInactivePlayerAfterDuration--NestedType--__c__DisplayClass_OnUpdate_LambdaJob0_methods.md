Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.KillAndDisableInactivePlayerAfterDuration/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.Network.DisconnectedTimer& disconnectedTimer, ProjectM.Network.User& user, ProjectM.Controller& controller)
		ulong local4 = 0

		if (disconnectedTimer.IsDisabled == False)
		    disconnectedTimer.Value = constant18
		      = controller.

		    if (this.disableDisconnectedDeadEnabled != False)

		        System.Boolean boolean = .HasComponent<ProjectM.Dead>(local4) //(Entity entity)

		        if (boolean != False)

		            ProjectM.Dead componentData = .GetComponentData<ProjectM.Dead>()
		            Unity.Collections.FixedString64 characterName = user.CharacterName
		              = user.
		            System.Byte byte0014 = user.CharacterName.bytes.offset0016.byte0014
		            System.Byte byte00142 = user.CharacterName.bytes.offset0032.byte0014

		            System.String string = System.String.Format()

		            UnityEngine.Debug.Log(string) //(Object message)
		            disconnectedTimer.IsDisabled = True
		        else
		        endif
                

		        if (this.inactivityKillEnabled == False)
                    goto INSN_18065B657
                endif
		        Unity.Entities.EntityManager entityManager = this.entityManager

		        System.Boolean boolean2 = EntityManagerExtensions.TryGetComponentData<ProjectM.Equipment>()

		        if (boolean2 == False)
                    goto INSN_18065B657
                endif
		        Unity.Entities.EntityManager entityManager2 = this.entityManager

		        System.Boolean boolean3 = EntityManagerExtensions.TryGetComponentData<ProjectM.IsSpellControlled>()

		        if (boolean3 != False)

		            System.Boolean boolean4 = ProjectM.ModifiableBool.op_Implicit()

		            if (boolean4 != False)
                        goto INSN_18065B657
                    endif
		        endif
                

		        System.Single fullLevel = entityManager2.GetFullLevel()
		        ulong local25 = 0

		        System.Single single = Unity.Mathematics.math.clamp(fullLevel, local25, 1) //(Single x, Single a, Single b)

		        if (disconnectedTimer.IsInSafeSpace == False)
                    goto INSN_18065B576
                endif

		        System.Single single2 = Unity.Mathematics.math.clamp(single, local25, 1) //(Single x, Single a, Single b)

		        INSN_18065B576:
		        Unity.Collections.FixedString64 characterName2 = user.CharacterName
		          = user.
		        System.Byte byte00143 = user.CharacterName.bytes.offset0016.byte0014
		        System.Byte byte00144 = user.CharacterName.bytes.offset0032.byte0014

		        System.String string2 = System.String.Format()

		        UnityEngine.Debug.Log(string2) //(Object message)
		    endif
            

		    .Add(local4) //(T& value)

		    INSN_18065B657:
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.KillAndDisableInactivePlayerAfterDuration/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.KillAndDisableInactivePlayerAfterDuration/<>c__DisplayClass6_0& displayClass)
		Unity.Collections.NativeList`1<Unity.Entities.Entity> entitiesToDisable = displayClass.entitiesToDisable
		this.deltaTime = constant1
		System.Boolean disableDisconnectedDeadEnabled = displayClass.disableDisconnectedDeadEnabled
		this.disableDisconnectedDeadEnabled = disableDisconnectedDeadEnabled
		Unity.Entities.EntityManager entityManager = displayClass.entityManager
		this.entityManager = entityManager
		System.Double serverTime = displayClass.serverTime
		this.serverTime = serverTime
		System.Int32 disableDisconnectedDeadTimer = displayClass.disableDisconnectedDeadTimer
		this.disableDisconnectedDeadTimer = disableDisconnectedDeadTimer
		System.Boolean inactivityKillEnabled = displayClass.inactivityKillEnabled
		this.inactivityKillEnabled = inactivityKillEnabled
		System.Single inactivityKillTimerMaxItemLevel = displayClass.inactivityKillTimerMaxItemLevel
		this.inactivityKillTimerMaxItemLevel = inactivityKillTimerMaxItemLevel
		System.Int32 inactivityKillTimeMin = displayClass.inactivityKillTimeMin
		this.inactivityKillTimeMin = inactivityKillTimeMin
		System.Int32 inactivityKillTimeMax = displayClass.inactivityKillTimeMax
		this.entitiesToDisable = entitiesToDisable
		this.inactivityKillTimeMax = inactivityKillTimeMax
		Unity.Collections.NativeList`1<Unity.Entities.Entity> entitiesToDestroy = displayClass.entitiesToDestroy
		System.Int32 inactivityKillSafeTimeAddition = displayClass.inactivityKillSafeTimeAddition
		this.inactivityKillSafeTimeAddition = inactivityKillSafeTimeAddition
		this.entitiesToDestroy = entitiesToDestroy
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.KillAndDisableInactivePlayerAfterDuration/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.KillAndDisableInactivePlayerAfterDuration/<>c__DisplayClass6_0& displayClass)
		Unity.Collections.NativeList`1<Unity.Entities.Entity> entitiesToDisable = this.entitiesToDisable
		displayClass.deltaTime = constant1
		System.Boolean disableDisconnectedDeadEnabled = this.disableDisconnectedDeadEnabled
		displayClass.disableDisconnectedDeadEnabled = disableDisconnectedDeadEnabled
		Unity.Entities.EntityManager entityManager = this.entityManager
		displayClass.entityManager = entityManager
		System.Double serverTime = this.serverTime
		displayClass.serverTime = serverTime
		System.Int32 disableDisconnectedDeadTimer = this.disableDisconnectedDeadTimer
		displayClass.disableDisconnectedDeadTimer = disableDisconnectedDeadTimer
		System.Boolean inactivityKillEnabled = this.inactivityKillEnabled
		displayClass.inactivityKillEnabled = inactivityKillEnabled
		System.Single inactivityKillTimerMaxItemLevel = this.inactivityKillTimerMaxItemLevel
		displayClass.inactivityKillTimerMaxItemLevel = inactivityKillTimerMaxItemLevel
		System.Int32 inactivityKillTimeMin = this.inactivityKillTimeMin
		displayClass.inactivityKillTimeMin = inactivityKillTimeMin
		System.Int32 inactivityKillTimeMax = this.inactivityKillTimeMax
		displayClass.entitiesToDisable = entitiesToDisable
		displayClass.inactivityKillTimeMax = inactivityKillTimeMax
		Unity.Collections.NativeList`1<Unity.Entities.Entity> entitiesToDestroy = this.entitiesToDestroy
		System.Int32 inactivityKillSafeTimeAddition = this.inactivityKillSafeTimeAddition
		displayClass.inactivityKillSafeTimeAddition = inactivityKillSafeTimeAddition
		displayClass.entitiesToDestroy = entitiesToDestroy
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.KillAndDisableInactivePlayerAfterDuration/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Gameplay.Systems.KillAndDisableInactivePlayerAfterDuration/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.KillAndDisableInactivePlayerAfterDuration/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.Systems.KillAndDisableInactivePlayerAfterDuration/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.Network.DisconnectedTimer disconnectedTimer = runtimes.For(local5) //(Int32 i)

		    ProjectM.Network.User user = .For(local5) //(Int32 i)

		    ProjectM.Controller controller = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.KillAndDisableInactivePlayerAfterDuration/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.KillAndDisableInactivePlayerAfterDuration componentSystem, ProjectM.Gameplay.Systems.KillAndDisableInactivePlayerAfterDuration/<>c__DisplayClass6_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(KillAndDisableInactivePlayerAfterDuration componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass6_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.KillAndDisableInactivePlayerAfterDuration/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.KillAndDisableInactivePlayerAfterDuration/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.Gameplay.Systems.RunWithoutJobSystem_0000153D$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.KillAndDisableInactivePlayerAfterDuration/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.KillAndDisableInactivePlayerAfterDuration/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.KillAndDisableInactivePlayerAfterDuration/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.Systems.KillAndDisableInactivePlayerAfterDuration/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


