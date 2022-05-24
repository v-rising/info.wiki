Type: Client


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Blood_CrimsonBeam/Client
	static System.Void Update(ProjectM.Scripting.ClientGameManager& game, ProjectM.Scripting.SelfClient& self)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0

		ProjectM.Gameplay.Scripting.Script_Blood_CrimsonBeam_DataClient component = .GetComponent<ProjectM.Gameplay.Scripting.Script_Blood_CrimsonBeam_DataClient>()

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_Blood_CrimsonBeam_DataClient>()

		System.Boolean boolean = game.TryGetOwner()

		if (boolean != False)

		    ProjectM.Gameplay.Scripting.Script_Blood_CrimsonBeam_DataShared component2 = .GetComponent<ProjectM.Gameplay.Scripting.Script_Blood_CrimsonBeam_DataShared>()

		    Unity.Transforms.Rotation component3 = .GetComponent<Unity.Transforms.Rotation>()

		    [instruction error - managed method being called is null]
		      = component3.

		    Unity.Transforms.Translation component4 = .GetComponent<Unity.Transforms.Translation>()
		      = component4.
		    ProjectM.TeamCheckerMain _TeamChecker = game._TeamChecker
		    Unity.Collections.NativeList`1<Unity.Entities.Entity> _TeamsChecked = game._TeamChecker._TeamsChecked

		    Unity.Collections.NativeArray`1<ProjectM.Scripting.HitResult> entitiesInBox = ProjectM.Scripting.Game/Physics.GetEntitiesInBox()

		    Unity.Collections.NativeArray`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean2 = .MoveNext()

		    if (boolean2 != False)

		        T current = .Current
		          = .

		        System.Boolean boolean3 = .CheckConditionGroup()

		        if (boolean3 != False)

		            [instruction error - managed method being called is null]

		            if (boolean3 == False)

		                System.Boolean isAllies = .IsAllies()

		                ProjectM.Gameplay.Scripting.Script_Blood_CrimsonBeam/Client.PlaySequences()
		            endif
                    

		            .Dispose()

		            if (local36 != 0)
                        goto INSN_181C0B740
                    endif
		        endif
                
		        return

		        INSN_181C0B740:



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Blood_CrimsonBeam/Client
	static System.Void PlaySequences(ProjectM.Scripting.HitResult& hit, System.Boolean isAlly, ProjectM.Scripting.ClientGameManager& game, ProjectM.Scripting.SelfClient& self)
		ulong local4 = 0

		Unity.Entities.DynamicBuffer`1<ProjectM.Gameplay.Scripting.Script_Blood_CrimsonBeam_HitSequenceElement> buffer = .GetBuffer<ProjectM.Gameplay.Scripting.Script_Blood_CrimsonBeam_HitSequenceElement>()
		ulong local6 = 0

		System.Int32 length = .Length

		if (length > 0)

		    ProjectM.Gameplay.Scripting.Script_Blood_CrimsonBeam_HitSequenceElement item = .Item

		    if (isAlly == item)
		        System.Single single = hit.Position.z
		        ProjectM.SequenceGUID local11 = item.SequenceGuid

		        ProjectM.SequenceState sequenceState = game.PlaySequenceOneShot()

		        Unity.Entities.DynamicBuffer`1<ProjectM.Gameplay.Scripting.Script_Blood_CrimsonBeam_HitSequenceElement> buffer2 = .GetBuffer<ProjectM.Gameplay.Scripting.Script_Blood_CrimsonBeam_HitSequenceElement>()
		    endif
            
		    local6 += 1

		    System.Int32 length2 = .Length
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Blood_CrimsonBeam/Client
	System.Void .ctor()

		base..ctor()
		return


