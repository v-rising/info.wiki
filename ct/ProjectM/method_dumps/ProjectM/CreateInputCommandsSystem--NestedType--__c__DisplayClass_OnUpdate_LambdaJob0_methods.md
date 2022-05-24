Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.CreateInputCommandsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.DynamicBuffer`1<ProjectM.Network.InputCommandBufferElement>& inputCommandBuffer, ProjectM.EntityInput& entityInput, ProjectM.Controller& controller)
		ulong local4 = 0
		ulong local6 = 0
		System.Single deltaTime = this.deltaTime

		System.Boolean boolean = controller.TryGetSyncedEntity(local6) //(Entity& entity)

		if (boolean != False)

		    System.Boolean boolean2 = .HasComponent(local6) //(Entity entity)

		    if (boolean2 == False)

		        System.Boolean boolean3 = .HasComponent(local6) //(Entity entity)

		        if (boolean3 == False)
		        else

		            ProjectM.Movement item = .Item
		            ProjectM.ModifiableBool canMove = item.CanMove
		            ProjectM.ForcePositionData forcePositionData = item.ForcePositionData

		            if (this.hasSpeedHackBeenEnabled != False)

		                if (this.hasSpeedHackBeenEnabled != False)
		                    System.Single local30 =  * this.speedHack
		                    deltaTime = local30

		                    .set_Item()
		                endif
                        
		            else
		            endif
                    
		        endif
                

		        System.Boolean boolean4 = .HasComponent()

		        if (boolean4 == False)
                    goto INSN_181B259EF
                endif

		        ProjectM.IsSpellControlled item2 = .Item
		        ulong local34 = 0
		        ProjectM.ModifiableBool local35 = item2.Value

		        System.Boolean boolean5 = ProjectM.ModifiableBool.op_Implicit(local35) //(ModifiableBool e)

		        if (boolean5 == False)
                    goto INSN_181B259EF
                endif
		        ulong local37 = 0

		        INSN_181B259EF:

		        System.Boolean boolean6 = .HasComponent(local34) //(Entity entity)

		        if (boolean6 != False)
                    goto INSN_181B25A28
                endif
		        ulong local39 = 0

		        INSN_181B25A28:

		        ProjectM.TargetDirection item3 = .Item
		        System.Single defaultRotationSpeed = item3.DefaultRotationSpeed
		          = item3.
		        System.Single rotationSpeed = item3.RotationSpeed
		        System.Single defaultRotationSpeed2 = item3.DefaultRotationSpeed
		        ulong local47 = 0
		        rotationSpeed = defaultRotationSpeed2

		        if (boolean6 != False)
                    goto INSN_181B25ABE
                endif

		        INSN_181B25ABE:
		        System.Int64 local49 = 1

		        if (boolean6 != False)
                    goto INSN_181B25AD0
                endif

		        INSN_181B25AD0:
		        System.Int64 local51 = 1

		        if (boolean6 == False)
                    goto INSN_181B25AE0
                endif
		        System.Int64 local52 = 1

		        INSN_181B25AE0:

		        if (local52 != 0)
                    goto INSN_181B25AEC
                endif

		        if (local51 != 0)
                    goto INSN_181B25AEC
                endif

		        if (local49 == 0)
                    goto INSN_181B25AFE
                endif

		        INSN_181B25AEC:

		        INSN_181B25AFE:

		        System.Boolean boolean7 = .HasComponent()

		        if (boolean7 == False)
                    goto INSN_181B25BF2
                endif
		        this._ComponentDataFromEntity_AbilityBar_Client_4 = constant59
		          = boolean7.
		        this._ComponentDataFromEntity_AbilityBar_Client_4 = deltaTime
		          = boolean7.
		        this._ComponentDataFromEntity_AbilityBar_Client_4 = constant59
		          = boolean7.
		        this._ComponentDataFromEntity_AbilityBar_Client_4 = deltaTime
		          = boolean7.
		        this._ComponentDataFromEntity_AbilityBar_Client_4 = constant59
		          = boolean7.
		        this._ComponentDataFromEntity_AbilityBar_Client_4 = deltaTime
		          = boolean7.
		        this._ComponentDataFromEntity_AbilityBar_Client_4 = constant59
		          = boolean7.
		        this._ComponentDataFromEntity_AbilityBar_Client_4 = deltaTime
		          = boolean7.
		        this._ComponentDataFromEntity_AbilityBar_Client_4 = constant59
		          = boolean7.
		        this._ComponentDataFromEntity_AbilityBar_Client_4 = deltaTime
		          = boolean7.
		        this._ComponentDataFromEntity_AbilityBar_Client_4 = constant59
		          = boolean7.
		        this._ComponentDataFromEntity_AbilityBar_Client_4 = deltaTime
		          = boolean7.
		        this._ComponentDataFromEntity_AbilityBar_Client_4 = boolean7

		        System.Boolean isCasting = .IsCasting()

		        if (isCasting == False)
                    goto INSN_181B25BF2
                endif

		        [instruction error - managed method being called is null]

		        INSN_181B25BF2:
		    else
		    endif
            
		    System.Int64 local58 = 2
		    System.Int32 128 = 128
		      = controller.
		      = controller.
		      = controller.
		      = controller.
		      = controller.
		      = controller.

		    if (isCasting != False)
                goto INSN_181B25C70
            endif
		      = controller.

		    System.Int32 int32 = inputCommandBuffer.Add(local58) //(T elem)

		    System.Int32 length = inputCommandBuffer.Length

		    if (length <= 240)
                goto INSN_181B25D16
            endif
		    ulong local63 = 0

		    inputCommandBuffer.RemoveAt(local63) //(Int32 index)

		    INSN_181B25D16:
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.CreateInputCommandsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.CreateInputCommandsSystem/<>c__DisplayClass7_0& displayClass)
		ProjectM.Network.ClientNetworkState clientNetworkState = displayClass.clientNetworkState
		this.frameCount = constant1
		System.Double time = displayClass.time
		this.time = time
		System.Single deltaTime = displayClass.deltaTime
		this.deltaTime = deltaTime
		System.Boolean hasSpeedHackBeenEnabled = displayClass.hasSpeedHackBeenEnabled
		this.hasSpeedHackBeenEnabled = hasSpeedHackBeenEnabled
		System.Double lastAbilityCastStartTime = displayClass.lastAbilityCastStartTime
		this.lastAbilityCastStartTime = lastAbilityCastStartTime
		System.Double speedHackTimeAddition = displayClass.speedHackTimeAddition
		this.speedHackTimeAddition = speedHackTimeAddition
		System.Single speedHack = displayClass.speedHack
		this.speedHack = speedHack
		System.Double serverTime = displayClass.serverTime
		this.clientNetworkState = clientNetworkState
		this.serverTime = serverTime
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CreateInputCommandsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.CreateInputCommandsSystem/<>c__DisplayClass7_0& displayClass)
		ProjectM.Network.ClientNetworkState clientNetworkState = this.clientNetworkState
		displayClass.frameCount = constant1
		System.Double time = this.time
		displayClass.time = time
		System.Single deltaTime = this.deltaTime
		displayClass.deltaTime = deltaTime
		System.Boolean hasSpeedHackBeenEnabled = this.hasSpeedHackBeenEnabled
		displayClass.hasSpeedHackBeenEnabled = hasSpeedHackBeenEnabled
		System.Double lastAbilityCastStartTime = this.lastAbilityCastStartTime
		displayClass.lastAbilityCastStartTime = lastAbilityCastStartTime
		System.Double speedHackTimeAddition = this.speedHackTimeAddition
		displayClass.speedHackTimeAddition = speedHackTimeAddition
		System.Single speedHack = this.speedHack
		displayClass.speedHack = speedHack
		System.Double serverTime = this.serverTime
		displayClass.clientNetworkState = clientNetworkState
		displayClass.serverTime = serverTime
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CreateInputCommandsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.CreateInputCommandsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CreateInputCommandsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.CreateInputCommandsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)
		ulong local3 = 0

		System.Int32 count = chunk.Count
		ulong local6 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    ProjectM.EntityInput entityInput = .For(local6) //(Int32 i)

		    ProjectM.Controller controller = .For(local6) //(Int32 i)
		    local6 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CreateInputCommandsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.CreateInputCommandsSystem componentSystem, ProjectM.CreateInputCommandsSystem/<>c__DisplayClass7_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(CreateInputCommandsSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass7_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<Unity.Entities.Disabled> componentDataFromEntity = .GetComponentDataFromEntity<Unity.Entities.Disabled>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Disabled_0 = constant15
		this._ComponentDataFromEntity_Disabled_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Movement> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.Movement>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_Movement_1 = constant19
		this._ComponentDataFromEntity_Movement_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.IsSpellControlled> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.IsSpellControlled>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_IsSpellControlled_2 = constant23
		this._ComponentDataFromEntity_IsSpellControlled_2.m_Cache = m_Cache3

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TargetDirection> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.TargetDirection>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache
		this._ComponentDataFromEntity_TargetDirection_3 = constant27
		this._ComponentDataFromEntity_TargetDirection_3.m_Cache = m_Cache4

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityBar_Client> componentDataFromEntity5 = .GetComponentDataFromEntity<ProjectM.AbilityBar_Client>()
		Unity.Entities.LookupCache m_Cache5 = componentDataFromEntity5.m_Cache
		this._ComponentDataFromEntity_AbilityBar_Client_4 = constant29
		this._ComponentDataFromEntity_AbilityBar_Client_4.m_Cache = m_Cache5
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CreateInputCommandsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.CreateInputCommandsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_00001284$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CreateInputCommandsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.CreateInputCommandsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.CreateInputCommandsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.CreateInputCommandsSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


