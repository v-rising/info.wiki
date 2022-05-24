Type: <>c__DisplayClass_ChangeDurabilityEvent_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_ChangeDurabilityEvent_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.User& user, ProjectM.Controller& controller)
		ulong local5 = 0
		ulong local6 = 0

		if (constant17 == constant16)
		    ProjectM.DebugEventsSystem <>4__this = this.<>4__this
		      = controller.

		    Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		    System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.Equipment>()

		    if (boolean != False)
		        ProjectM.EquipmentType equipmentType = this.equipmentType

		        if (equipmentType == 10)
                    goto INSN_180812952
                endif

		        ProjectM.NetworkedEntity equipmentEntity = entityManager.GetEquipmentEntity()
		        ProjectM.DebugEventsSystem <>4__this2 = this.<>4__this
		        System.Int32 version = equipmentEntity._Entity.Version

		        Unity.Entities.EntityManager entityManager2 = <>4__this2.EntityManager

		        System.Boolean boolean2 = EntityManagerExtensions.TryGetComponentData<ProjectM.Shared.Durability>()

		        if (boolean2 != False)
		            System.Single amount = this.amount

		            .ApplyDurabilityChangeBySpellUsed(amount) //(Single spellCost)
		            ProjectM.DebugEventsSystem <>4__this3 = this.<>4__this

		            Unity.Entities.EntityManager entityManager3 = <>4__this3.EntityManager

		            .SetComponentData<ProjectM.Shared.Durability>()

		            System.String string = System.String.Format("ChangeDurabilityEvent - Changed durability: {0} of equippedItem: {1} with equipmentType: {2}", entityManager3, entityManager3, entityManager3) //(String format, Object arg0, Object arg1, Object arg2)

		            UnityEngine.Debug.Log(string) //(Object message)
		        endif
                
		    endif
            
		    return

		    INSN_180812952:

		    ..ctor(16, 232) //(Int32 initialCapacity, Allocator allocator)

		    .GetAllEquipmentEntities()

		    System.Int32 length = .Length

		    if (length > 0)

		        Unity.Entities.Entity item = .Item
		        ProjectM.DebugEventsSystem <>4__this4 = this.<>4__this

		        Unity.Entities.EntityManager entityManager4 = <>4__this4.EntityManager

		        System.Boolean boolean3 = EntityManagerExtensions.TryGetComponentData<ProjectM.Shared.Durability>()

		        if (boolean3 == False)
                    goto INSN_180812AF9
                endif
		        System.Single amount2 = this.amount
		        ulong local37 = 0

		        entityManager4.ApplyDurabilityChangeBySpellUsed(amount2) //(Single spellCost)
		        ProjectM.DebugEventsSystem <>4__this5 = this.<>4__this

		        Unity.Entities.EntityManager entityManager5 = <>4__this5.EntityManager

		        .SetComponentData<ProjectM.Shared.Durability>(item, local37) //(Entity entity, T componentData)

		        System.String string2 = System.String.Format("ChangeDurabilityEvent - Changed durability: {0} of equippedItem: {1} with equipmentType: {2}", entityManager5, entityManager5, entityManager5) //(String format, Object arg0, Object arg1, Object arg2)

		        UnityEngine.Debug.Log(string2) //(Object message)

		        INSN_180812AF9:
		        local6 += 1

		        System.Int32 length2 = .Length
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_ChangeDurabilityEvent_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.DebugEventsSystem/<>c__DisplayClass44_0& displayClass)
		this.fromUserIndex = constant1
		ProjectM.DebugEventsSystem <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this
		ProjectM.EquipmentType equipmentType = displayClass.equipmentType
		this.equipmentType = equipmentType
		System.Single amount = displayClass.amount
		this.amount = amount
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_ChangeDurabilityEvent_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.DebugEventsSystem/<>c__DisplayClass44_0& displayClass)
		displayClass.fromUserIndex = constant1
		ProjectM.DebugEventsSystem <>4__this = this.<>4__this
		displayClass.<>4__this = <>4__this
		ProjectM.EquipmentType equipmentType = this.equipmentType
		displayClass.equipmentType = equipmentType
		System.Single amount = this.amount
		displayClass.amount = amount
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_ChangeDurabilityEvent_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_ChangeDurabilityEvent_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_ChangeDurabilityEvent_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_ChangeDurabilityEvent_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Network.User user = .For(local5) //(Int32 i)

		    ProjectM.Controller controller = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_ChangeDurabilityEvent_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.DebugEventsSystem componentSystem, ProjectM.DebugEventsSystem/<>c__DisplayClass44_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(DebugEventsSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass44_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_ChangeDurabilityEvent_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_ChangeDurabilityEvent_LambdaJob0 <>c__DisplayClass_ChangeDurabilityEvent_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_ChangeDurabilityEvent_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.DebugEventsSystem/ProjectM.<>c__DisplayClass_ChangeDurabilityEvent_LambdaJob0>()
		return


