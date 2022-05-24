Type: OnGameplayEventAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.OnGameplayEventAuthoring
	ProjectM.OnGameplayEventAuthoring/GameplayEventId_EditorArray ProjectM.IOnGameplayEvent.get_EventIds()
		ProjectM.OnGameplayEventAuthoring/GameplayEventId_EditorArray eventIds = this.EventIds
		return eventIds



	Generated Pseudocode:

	Declaring Type: ProjectM.OnGameplayEventAuthoring
	System.Void AddEventId(ProjectM.GameplayEventId_Editor eventId)
		ProjectM.OnGameplayEventAuthoring/GameplayEventId_EditorArray eventIds = this.EventIds

		if (eventIds == 0)
		    ProjectM.OnGameplayEventAuthoring/GameplayEventId_EditorArray gameplayEventId_EditorArray = new ProjectM.OnGameplayEventAuthoring/GameplayEventId_EditorArray()

		    gameplayEventId_EditorArray..ctor()
		    this.EventIds = gameplayEventId_EditorArray
		endif
        

		eventIds.Add()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.OnGameplayEventAuthoring
	System.Void ConvertEventIds(Unity.Entities.Entity entity, Unity.Entities.EntityManager entityManager, System.Int32& index, System.Int32& count)

		System.Boolean boolean = .HasComponent<ProjectM.GameplayEventIdMapping>(entity) //(Entity entity)

		if (boolean == False)

		    Unity.Entities.DynamicBuffer`1<ProjectM.GameplayEventIdMapping> dynamicBuffer = .AddBuffer<ProjectM.GameplayEventIdMapping>(entity) //(Entity entity)
		else

		    Unity.Entities.DynamicBuffer`1<ProjectM.GameplayEventIdMapping> buffer = .GetBuffer<ProjectM.GameplayEventIdMapping>(entity) //(Entity entity)
		endif
        

		System.Int32 length = .Length
		index.m_value = length
		ProjectM.OnGameplayEventAuthoring/GameplayEventId_EditorArray eventIds = this.EventIds

		System.Int32 count = eventIds.Count
		ulong local12 = 0
		eventIds.array = count
		ProjectM.OnGameplayEventAuthoring/GameplayEventId_EditorArray eventIds2 = this.EventIds

		System.Int32 count2 = eventIds2.Count

		if (local12 >= count2)
            goto INSN_181A1EBB7
        endif
		ProjectM.OnGameplayEventAuthoring/GameplayEventId_EditorArray eventIds3 = this.EventIds

		ProjectM.GameplayEventId_Editor item = eventIds2.Item
		ulong local18 = 0

		ProjectM.GameplayEventId gameplayEventId = eventIds2.Convert()

		System.Int32 int32 = eventIds2.Add(local18) //(T elem)
		ProjectM.OnGameplayEventAuthoring/GameplayEventId_EditorArray eventIds4 = this.EventIds
		local12 += 1

		INSN_181A1EBB7:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.OnGameplayEventAuthoring
	System.String GetHeaderName()
		return "DOESNT MATTER BECAUSE WE WILL NOT USE THIS OUTSIDE THE EDITOR"



	Generated Pseudocode:

	Declaring Type: ProjectM.OnGameplayEventAuthoring
	System.Void .ctor()

		base..ctor()
		return


