Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_GenerateAggro/Server
	static Unity.Entities.Entity GetEntity(ProjectM.Gameplay.Scripting.Script_Buff_GenerateAggro_Target target, ProjectM.Scripting.SelfServer& self, ProjectM.Scripting.ServerGameManager& game)
		System.Int32 local3 = target.value__

		if (local3 != 0)

		    if (local3 != 0)

		        if (local3 != 1)

		            System.String string = System.String.Format("Unknown {0}.{1} supplied!", "Script_Buff_GenerateAggro_Target", "Unknown {0}.{1} supplied!") //(String format, Object arg0, Object arg1)

		            UnityEngine.Debug.LogError(string) //(Object message)
		            ulong local7 = 0
		            return local7
		        endif
                

		        ProjectM.SpellTarget component = .GetComponent<ProjectM.SpellTarget>()
		        return constant25
		    endif
            

		    ProjectM.Buff component2 = .GetComponent<ProjectM.Buff>()
		    return local10
		endif
        

		Unity.Entities.Entity owner = game.GetOwner()
		return owner



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_GenerateAggro/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local3 = 0

		Unity.Entities.DynamicBuffer`1<ProjectM.AggroBuffer> buffer = .GetBuffer<ProjectM.AggroBuffer>()

		Unity.Entities.Entity entity = ProjectM.Gameplay.Scripting.Script_Buff_GenerateAggro/Server.GetEntity()

		Unity.Entities.Entity entity2 = ProjectM.Gameplay.Scripting.Script_Buff_GenerateAggro/Server.GetEntity()
		ulong local9 = 0

		System.Boolean boolean = Unity.Entities.Entity.op_Equality(entity, entity2) //(Entity lhs, Entity rhs)

		if (boolean == False)

		    game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_Buff_GenerateAggro_DataServer>(entity, local9) //(Entity entity, T component)

		    if (boolean == False)
                goto INSN_181C147AA
            endif

		    Unity.Entities.DynamicBuffer`1<ProjectM.AggroBuffer> buffer2 = game.GetBuffer<ProjectM.AggroBuffer>()

		    System.Int32 int32 = ProjectM.AggroUtility.Add()

		    System.Boolean boolean2 = ProjectM.AggroUtility.TryFindExternalElementIndex()

		    if (boolean2 == False)

		        ProjectM.ModifiableFloat modifiableFloat = ProjectM.ModifiableFloat.Create()

		        System.Int32 int322 = game.Add(entity) //(T elem)
		    else
		    endif
            

		    T item = game.Item

		    System.Single single = game.ApplyModification<System.Single, ProjectM.ModifiableFloat>()
		    //UNKNOWN CLASS OFFSET READ HERE

		    game.set_Item()

		    game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_Buff_GenerateAggro_DataServer>()
		else
		    Unity.Entities.EntityManager _EntityManager = game._EntityManager

		    System.String debugName = UnsafeEntityManagerUtility.GetDebugName(_EntityManager, entity) //(EntityManager entityManager, Entity entity)

		    System.String string = System.String.Concat("Script_Buff_GenerateAggro tried generating aggro towards self. Entity: ", debugName) //(String str0, String str1)

		    UnityEngine.Debug.LogWarning(string) //(Object message)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_GenerateAggro/Server
	static System.Void Destroy(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)

		ProjectM.Gameplay.Scripting.Script_Buff_GenerateAggro_DataServer component = .GetComponent<ProjectM.Gameplay.Scripting.Script_Buff_GenerateAggro_DataServer>()

		Unity.Entities.Entity entity = ProjectM.Gameplay.Scripting.Script_Buff_GenerateAggro/Server.GetEntity()

		Unity.Entities.Entity entity2 = ProjectM.Gameplay.Scripting.Script_Buff_GenerateAggro/Server.GetEntity()

		System.Boolean boolean = game.TryGetBuffer<ProjectM.ExternalAggroBufferElement>()

		if (boolean != False)
		    ulong local9 = 0

		    System.Int32 length = game.Length

		    if (length > 0)

		        T item = game.Item

		        [instruction error - managed method being called is null]

		        if (item == 0)
		            local9 += 1

		            System.Int32 length2 = game.Length
		        else

		            System.Boolean boolean2 = game.RemoveModification<ProjectM.ModifiableFloat>()

		            game.set_Item(local9, entity) //(Int32 index, T value)
		        endif
                

		        ProjectM.AggroUtility.CleanupExternalAggroBuffer()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_Buff_GenerateAggro/Server
	System.Void .ctor()

		base..ctor()
		return


