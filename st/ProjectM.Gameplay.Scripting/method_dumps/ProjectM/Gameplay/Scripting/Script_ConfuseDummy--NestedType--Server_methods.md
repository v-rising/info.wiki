Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_ConfuseDummy/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local2 = 0
		ulong local3 = 0

		ProjectM.Script_ConfuseDummy_DataServer component = game.GetComponent<ProjectM.Script_ConfuseDummy_DataServer>()

		Unity.Entities.DynamicBuffer`1<ProjectM.Script_ConfuseDummy_BuffedEntitiesBuffer> buffer = game.GetBuffer<ProjectM.Script_ConfuseDummy_BuffedEntitiesBuffer>()

		Unity.Transforms.Translation component2 = game.GetComponent<Unity.Transforms.Translation>()
		  = component2.

		Unity.Entities.Entity owner = game.GetOwner()

		Unity.Collections.NativeList`1<ProjectM.CastResult> nativeList = game.OverlappingCircle()

		System.Int32 length = game.Length

		if (length > 0)

		    T item = game.Item

		    System.Boolean boolean = game.TryGetBuffer<ProjectM.AggroBuffer>()

		    if (boolean != False)

		        System.Int32 length2 = .Length

		        if (length2 != 0)

		            T item2 = .Item
		              = .
		              = .

		            [instruction error - managed method being called is null]

		            if (item2 == 0)

		                System.Int32 int32 = ProjectM.AggroUtility.Add()

		                Unity.Entities.DynamicBuffer`1<ProjectM.ExternalAggroBufferElement> buffer2 = .GetBuffer<ProjectM.ExternalAggroBufferElement>()

		                if (item2 == 0)
                            goto INSN_181907DF1
                        endif

		                System.Boolean boolean2 = ProjectM.AggroUtility.TryFindExternalElementIndex()

		                if (boolean2 == False)

		                    ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.Create()

		                    System.Int32 int322 = .Add()
		                else
		                endif
                        

		                T item3 = .Item

		                System.Single single = .ApplyModification<System.Single, ProjectM.ModifiableFloat>()
		                //UNKNOWN CLASS OFFSET READ HERE

		                .set_Item()

		                System.Int32 int323 = .Add(game) //(T elem)
		            endif
                    
		            local3 += 1

		            System.Int32 length3 = game.Length

		            INSN_181907DF1:
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_ConfuseDummy/Server
	static System.Void Update(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.EntityCreator component = .GetComponent<ProjectM.EntityCreator>()
		  = component.
		Unity.Entities.EntityManager _EntityManager = game._EntityManager

		System.Boolean boolean = .Exists()

		if (boolean == False)

		    game.Destroy()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_ConfuseDummy/Server
	static System.Void Destroy(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local2 = 0

		Unity.Entities.DynamicBuffer`1<ProjectM.Script_ConfuseDummy_BuffedEntitiesBuffer> buffer = .GetBuffer<ProjectM.Script_ConfuseDummy_BuffedEntitiesBuffer>()
		ulong local4 = 0

		System.Int32 length = .Length

		if (length > 0)

		    T item = .Item
		      = .

		    System.Boolean boolean = game.HasComponent<ProjectM.PrefabGUID>()

		    if (boolean != False)

		        Unity.Entities.DynamicBuffer`1<ProjectM.ExternalAggroBufferElement> buffer2 = game.GetBuffer<ProjectM.ExternalAggroBufferElement>()
		        ulong local10 = 0

		        System.Int32 length2 = .Length

		        if (length2 > 0)

		            T item2 = .Item

		            [instruction error - managed method being called is null]

		            if (item2 == 0)
		                local10 += 1

		                System.Int32 length3 = .Length
		            else

		                System.Boolean boolean2 = game.RemoveModification<ProjectM.ModifiableFloat>()

		                .set_Item()
		            endif
                    

		            ProjectM.AggroUtility.CleanupExternalAggroBuffer()
		        endif
                
		        local4 += 1

		        System.Int32 length4 = .Length
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_ConfuseDummy/Server
	System.Void .ctor()

		base..ctor()
		return


