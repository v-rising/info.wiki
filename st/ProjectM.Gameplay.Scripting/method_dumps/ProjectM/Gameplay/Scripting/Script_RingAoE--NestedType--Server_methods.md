Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_RingAoE/Server
	static System.Void Update(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0

		ProjectM.Gameplay.Scripting.RingAoE_DataShared component = .GetComponent<ProjectM.Gameplay.Scripting.RingAoE_DataShared>()
		System.Int32 eventId = component.GameplayEventId.EventId
		System.Single timeBetweenHits = component.TimeBetweenHits

		ProjectM.EntityOwner component2 = game.GetComponent<ProjectM.EntityOwner>()

		Unity.Transforms.Translation component3 = .GetComponent<Unity.Transforms.Translation>()
		  = component3.

		ProjectM.Age component4 = game.GetComponent<ProjectM.Age>()

		Unity.Collections.NativeArray`1<ProjectM.Scripting.HitResult> entitiesInSphere = ProjectM.Scripting.Game/Physics.GetEntitiesInSphere()

		Unity.Entities.DynamicBuffer`1<ProjectM.Gameplay.Scripting.HitList> buffer = .GetBuffer<ProjectM.Gameplay.Scripting.HitList>()

		Unity.Collections.NativeArray`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    T current = .Current
		    ulong local22 = 0

		    Unity.Transforms.Translation component5 = .GetComponent<Unity.Transforms.Translation>()
		      = component5.

		    Unity.Entities.DynamicBuffer`1<ProjectM.Gameplay.Scripting.HitList> buffer2 = .GetBuffer<ProjectM.Gameplay.Scripting.HitList>()
		    ulong local26 = 0

		    System.Int32 length = .Length
		    System.Int32 local28 = length - 1

		    T item = .Item

		    while (local28 <= 0)

		        [instruction error - managed method being called is null]

		        if (item != 0)

		            .RemoveAtSwapBack()
		        endif
                
		    endwhile
            
		    goto INSN_181CEEAD9
            

		    if (1 == 0)

		        game.CreateGameplayEvent()

		        System.Int32 int32 = .Add()
		    endif
            
		    ulong local40 = 0

		    .Dispose()

		    if (local41 != 0)
                goto INSN_181CEED0C
            endif

		    .SetComponentImmediate<ProjectM.Gameplay.Scripting.RingAoE_DataShared>()

		    .Destroy()
		    return

		    INSN_181CEED0C:



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_RingAoE/Server
	System.Void .ctor()

		base..ctor()
		return


