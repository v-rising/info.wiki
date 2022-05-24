Type: <>c__DisplayClass_OnUpdate_LambdaJob2


	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCastingStateSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void OriginalLambdaBody(ProjectM.AbilityCastStartedEvent& castStartedEvent)
		Unity.Entities.Entity ability = castStartedEvent.Ability
		ulong local6 = 0

		System.Boolean boolean = this.HasComponent(ability) //(Entity entity)

		if (boolean != False)

		    System.Boolean boolean2 = .HasComponent()

		    if (boolean2 != False)

		        Unity.Entities.DynamicBuffer`1<T> item = .Item
		          = item.
		          = item.
		          = item.
		          = item.
		          = item.
		          = item.
		          = item.
		          = item.
		          = item.
		          = item.
		          = item.
		          = item.

		        T item2 = .Item
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .

		        System.Boolean boolean3 = ProjectM.ModifiableBool.op_Implicit()
		        ulong local14 = 0

		        if (boolean3 == False)
		        else

		            System.Single single = Unity.Mathematics.math.length()
		            System.Int64 local17 = 1

		            if (single <= local14)
		            endif
                    
		            System.Boolean local18 = local17 != 0

		            System.Boolean boolean4 = .HasComponent()

		            if (boolean4 != False)
                        goto INSN_181BE3BA4
                    endif

		            INSN_181BE3BA4:

		            T item3 = .Item
		            ulong local21 = 0
		              = .
		              = .
		              = .
		              = .
		              = .
		              = .

		            [instruction error - managed method being called is null]

		            [instruction error - managed method being called is null]

		            System.Boolean boolean5 = .HasComponent()

		            if (boolean5 == False)
                        goto INSN_181BE3D4B
                    endif

		            T item4 = .Item
		            this._ComponentDataFromEntity_Equipment_3 = constant73
		              = .
		            this._ComponentDataFromEntity_Equipment_3 = 
		              = .
		            this._ComponentDataFromEntity_Equipment_3 = constant73
		              = .
		            this._ComponentDataFromEntity_Equipment_3 = 
		              = .
		            this._ComponentDataFromEntity_Equipment_3 = constant73
		              = .
		            this._ComponentDataFromEntity_Equipment_3 = 
		              = .
		            this._ComponentDataFromEntity_Equipment_3 = constant73
		              = .
		            this._ComponentDataFromEntity_Equipment_3 = 
		            this._ComponentDataFromEntity_Equipment_3 = constant74
		              = .
		            this._ComponentDataFromEntity_Equipment_3 = 
		              = .
		            this._ComponentDataFromEntity_Equipment_3 = constant74
		              = .
		            this._ComponentDataFromEntity_Equipment_3 = 
		              = .
		            this._ComponentDataFromEntity_Equipment_3 = constant74
		              = .
		            this._ComponentDataFromEntity_Equipment_3 = 
		              = .
		            this._ComponentDataFromEntity_Equipment_3 = item4

		            Unity.Entities.Entity syncedEntityOrNull = .GetSyncedEntityOrNull()

		            System.Boolean boolean6 = .HasComponent(syncedEntityOrNull) //(Entity entity)

		            if (boolean6 == False)
                        goto INSN_181BE3D46
                    endif

		            T item5 = .Item
		              = .
		              = .

		            INSN_181BE3D46:

		            INSN_181BE3D4B:

		            T item6 = .Item

		            T item7 = .Item
		              = .
		              = .

		            T item8 = .Item
		              = .

		            [instruction error - managed method being called is null]
		              = .

		            [instruction error - managed method being called is null]
		              = .

		            UnityEngine.Vector3 up = UnityEngine.Vector3.up
		            System.Single single2 = up.z

		            System.Single single3 = UnityEngine.Vector3.SignedAngle()

		            Unity.Mathematics.float3 float3 = Unity.Mathematics.math.normalize()
		            System.Single single4 = float3.z
		            ulong local47 = 0

		            ..ctor(local47) //(float3x3 m)
		            Unity.Entities.Entity ability2 = castStartedEvent.Ability

		            System.Boolean boolean7 = .HasComponent(ability2) //(Entity entity)

		            if (boolean7 == False)
                        goto INSN_181BE4108
                    endif

		            T item9 = .Item

		            Unity.Entities.Entity syncedEntityOrNull2 = .GetSyncedEntityOrNull()

		            INSN_181BE4108:

		            System.Int32 length = .Length

		            if (length <= 0)
                        goto INSN_181BE46B1
                    endif

		            ProjectM.AbilityCastSequenceData item10 = .Item

		            [instruction error - managed method being called is null]
		            ProjectM.SequenceGUID local57 = item10.SequencePrefab

		            System.Boolean boolean8 = .TryGetValue()

		            if (boolean8 != False)
                        goto INSN_181BE41D8
                    endif

		            System.String string = System.String.Format("Missing Prefab {0}", item10) //(String format, Object arg0)

		            UnityEngine.Debug.LogError(string) //(Object message)

		            INSN_181BE41D8:
		            EntityCommandBufferSafe commandBuffer = this.commandBuffer

		            T item11 = .Item
		              = .

		            T item12 = .Item

		            ProjectM.SequenceState sequenceState = ProjectM.SequenceUtility.PlaySequence()

		            .AssertEntitySpawnedWithinECB()

		            [instruction error - managed method being called is null]

		            Unity.Collections.FixedString64 fixedString64 = Unity.Collections.FixedString64.op_Implicit()
		              = fixedString64.

		            ProjectM.SequenceStateExtensions.SetBlackboardDefaultValue<System.Int32>()

		            Unity.Collections.FixedString64 fixedString642 = Unity.Collections.FixedString64.op_Implicit()
		              = fixedString642.

		            ProjectM.SequenceStateExtensions.SetBlackboardDefaultValue<Unity.Entities.Entity>()

		            Unity.Collections.FixedString64 fixedString643 = Unity.Collections.FixedString64.op_Implicit()
		              = fixedString643.

		            ProjectM.SequenceStateExtensions.SetBlackboardDefaultValue<System.Boolean>()

		            Unity.Collections.FixedString64 fixedString644 = Unity.Collections.FixedString64.op_Implicit()
		              = fixedString644.

		            ProjectM.SequenceStateExtensions.SetBlackboardDefaultValue<System.Single>()

		            Unity.Collections.FixedString64 fixedString645 = Unity.Collections.FixedString64.op_Implicit()
		              = fixedString645.

		            ProjectM.SequenceStateExtensions.SetBlackboardDefaultValue<Unity.Mathematics.quaternion>()

		            Unity.Collections.FixedString64 fixedString646 = Unity.Collections.FixedString64.op_Implicit()
		              = fixedString646.

		            ProjectM.SequenceStateExtensions.SetBlackboardDefaultValue<System.Boolean>()

		            Unity.Collections.FixedString64 fixedString647 = Unity.Collections.FixedString64.op_Implicit()
		              = fixedString647.

		            ProjectM.SequenceStateExtensions.SetBlackboardDefaultValue<System.Single>()

		            Unity.Collections.FixedString64 fixedString648 = Unity.Collections.FixedString64.op_Implicit()
		              = fixedString648.

		            ProjectM.SequenceStateExtensions.SetBlackboardDefaultValue<System.Single>()

		            Unity.Collections.FixedString64 fixedString649 = Unity.Collections.FixedString64.op_Implicit()
		              = fixedString649.
		            System.Byte byte0014 = fixedString649.bytes.offset0032.byte0014

		            ProjectM.SequenceStateExtensions.SetBlackboardDefaultValue<System.Single>()
		            this.commandBuffer = SetBlackboardDefaultValue
		            this.commandBuffer = byte0014
		            this.commandBuffer = SetBlackboardDefaultValue
		            this.commandBuffer = SetBlackboardDefaultValue
		            this.commandBuffer = SetBlackboardDefaultValue
		            this.commandBuffer = SetBlackboardDefaultValue
		            this.commandBuffer = SetBlackboardDefaultValue
		            this.commandBuffer = SetBlackboardDefaultValue
		            this.commandBuffer = SetBlackboardDefaultValue
		            this.commandBuffer = SetBlackboardDefaultValue
		            this.commandBuffer = SetBlackboardDefaultValue
		            this.commandBuffer = SetBlackboardDefaultValue
		            this.commandBuffer = SetBlackboardDefaultValue
		            local6 += 1

		            System.Int32 length2 = .Length

		            INSN_181BE46B1:
		        endif
                
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCastingStateSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void ReadFromDisplayClass(ProjectM.AbilityCastingStateSystem_Client/<>c__DisplayClass2_0& displayClass)
		Unity.Entities.BufferFromEntity`1<ProjectM.AbilityCastSequenceData> getAbilityCastSequenceData = displayClass.getAbilityCastSequenceData
		  = displayClass.
		this.getAbilityCastSequenceData = getAbilityCastSequenceData
		this. = 
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = displayClass.prefabLookupMap
		this.prefabLookupMap = prefabLookupMap
		EntityCommandBufferSafe commandBuffer = displayClass.commandBuffer
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCastingStateSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void WriteToDisplayClass(ProjectM.AbilityCastingStateSystem_Client/<>c__DisplayClass2_0& displayClass)
		  = this.
		displayClass.getAbilityCastSequenceData = constant1
		displayClass. = 
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap = this.prefabLookupMap
		displayClass.prefabLookupMap = prefabLookupMap
		EntityCommandBufferSafe commandBuffer = this.commandBuffer
		displayClass.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCastingStateSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.AbilityCastingStateSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCastingStateSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.AbilityCastingStateSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.AbilityCastStartedEvent abilityCastStartedEvent = runtimes.For(local5) //(Int32 i)

		    this.OriginalLambdaBody(abilityCastStartedEvent) //(AbilityCastStartedEvent& castStartedEvent)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCastingStateSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void ScheduleTimeInitialize(ProjectM.AbilityCastingStateSystem_Client componentSystem, ProjectM.AbilityCastingStateSystem_Client/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(AbilityCastingStateSystem_Client componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityBar_Client> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.AbilityBar_Client>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_AbilityBar_Client_0 = constant20
		this._ComponentDataFromEntity_AbilityBar_Client_0.m_Cache = m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Movement> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.Movement>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this._ComponentDataFromEntity_Movement_1 = constant24
		this._ComponentDataFromEntity_Movement_1.m_Cache = m_Cache2

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Mounter> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.Mounter>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache
		this._ComponentDataFromEntity_Mounter_2 = constant28
		this._ComponentDataFromEntity_Mounter_2.m_Cache = m_Cache3

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Equipment> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.Equipment>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache
		this._ComponentDataFromEntity_Equipment_3 = constant32
		this._ComponentDataFromEntity_Equipment_3.m_Cache = m_Cache4

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EquippableData> componentDataFromEntity5 = .GetComponentDataFromEntity<ProjectM.EquippableData>()
		Unity.Entities.LookupCache m_Cache5 = componentDataFromEntity5.m_Cache
		this._ComponentDataFromEntity_EquippableData_4 = constant36
		this._ComponentDataFromEntity_EquippableData_4.m_Cache = m_Cache5

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Rotation> componentDataFromEntity6 = .GetComponentDataFromEntity<Unity.Transforms.Rotation>()
		Unity.Entities.LookupCache m_Cache6 = componentDataFromEntity6.m_Cache
		this._ComponentDataFromEntity_Rotation_5 = constant40
		this._ComponentDataFromEntity_Rotation_5.m_Cache = m_Cache6

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.EntityAimData> componentDataFromEntity7 = .GetComponentDataFromEntity<ProjectM.EntityAimData>()
		Unity.Entities.LookupCache m_Cache7 = componentDataFromEntity7.m_Cache
		this._ComponentDataFromEntity_EntityAimData_6 = constant44
		this._ComponentDataFromEntity_EntityAimData_6.m_Cache = m_Cache7

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> componentDataFromEntity8 = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		Unity.Entities.LookupCache m_Cache8 = componentDataFromEntity8.m_Cache
		this._ComponentDataFromEntity_Translation_7 = constant48
		this._ComponentDataFromEntity_Translation_7.m_Cache = m_Cache8

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityTarget> componentDataFromEntity9 = .GetComponentDataFromEntity<ProjectM.AbilityTarget>()
		Unity.Entities.LookupCache m_Cache9 = componentDataFromEntity9.m_Cache
		this._ComponentDataFromEntity_AbilityTarget_8 = constant49
		this._ComponentDataFromEntity_AbilityTarget_8.m_Cache = m_Cache9
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.AbilityCastingStateSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.AbilityCastingStateSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2 <>c__DisplayClass_OnUpdate_LambdaJob2 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.AbilityCastingStateSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.AbilityCastingStateSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2>()
		return


