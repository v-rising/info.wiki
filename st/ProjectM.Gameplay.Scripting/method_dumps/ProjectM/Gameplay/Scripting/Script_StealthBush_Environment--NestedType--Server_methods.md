Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_StealthBush_Environment/Server
	static System.Void Spawn(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local2 = 0

		ProjectM.Gameplay.Scripting.Script_StealthBush_Environment_Data component = game.GetComponent<ProjectM.Gameplay.Scripting.Script_StealthBush_Environment_Data>()

		if (component != 0)
		    System.Int64 local5 = 2
		    Unity.Entities.ComponentType[] local6 = new Unity.Entities.ComponentType[2]

		    Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.Gameplay.Scripting.Script_StealthBush_Environment_Data>()
		    local6[0] = componentType

		    Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Gameplay.Scripting.Script_StealthBush_Environment_HitSpheres>()
		    local6[1] = componentType2

		    Unity.Entities.EntityQuery entityQuery = .CreateEntityQuery()
		    System.Int32 2 = 2

		    Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .ToEntityArray()

		    Unity.Transforms.LocalToWorld component2 = .GetComponent<Unity.Transforms.LocalToWorld>()
		      = component2.
		      = component2.
		      = component2.

		    Unity.Mathematics.float3 position = .Position
		    System.Single single = position.z

		    Unity.Entities.DynamicBuffer`1<ProjectM.Gameplay.Scripting.Script_StealthBush_Environment_HitSpheres> buffer = .GetBuffer<ProjectM.Gameplay.Scripting.Script_StealthBush_Environment_HitSpheres>()

		    if (buffer > 0)
		        Unity.Entities.BufferHeader* local22 = buffer.m_Buffer

		        [instruction error - managed method being called is null]

		        if (buffer == 0)

		            ProjectM.Gameplay.Scripting.Script_StealthBush_Environment_Data component3 = game.GetComponent<ProjectM.Gameplay.Scripting.Script_StealthBush_Environment_Data>()

		            Unity.Entities.DynamicBuffer`1<ProjectM.Gameplay.Scripting.Script_StealthBush_Environment_HitSpheres> buffer2 = game.GetBuffer<ProjectM.Gameplay.Scripting.Script_StealthBush_Environment_HitSpheres>()

		            Unity.Transforms.LocalToWorld component4 = game.GetComponent<Unity.Transforms.LocalToWorld>()
		              = component4.
		              = component4.
		              = component4.

		            Unity.Mathematics.float3 position2 = game.Position
		            ulong local31 = 0
		            System.Single single2 = position2.z

		            System.Int32 length = .Length

		            if (length > 0)

		                T item = .Item
		                ulong local35 = 0

		                System.Int32 length2 = .Length

		                if (length2 > 0)

		                    T item2 = .Item

		                    if (constant64 > constant54)
                                goto INSN_181CEBC9F
                            endif
		                    local35 += 1

		                    System.Int32 length3 = .Length
		                endif
                        
		                local31 += 1

		                System.Int32 length4 = .Length

		                INSN_181CEBC9F:

		                game.RemoveComponent<ProjectM.Gameplay.Scripting.Script_StealthBush_Environment_Data>()

		                Unity.Entities.DynamicBuffer`1<ProjectM.Gameplay.Scripting.Script_StealthBush_Environment_HitSpheres> buffer3 = game.GetBuffer<ProjectM.Gameplay.Scripting.Script_StealthBush_Environment_HitSpheres>()

		                Unity.Entities.DynamicBuffer`1<ProjectM.Gameplay.Scripting.Script_StealthBush_Environment_HitSpheres> buffer4 = game.GetBuffer<ProjectM.Gameplay.Scripting.Script_StealthBush_Environment_HitSpheres>()
		                ulong local44 = 0

		                System.Int32 length5 = .Length

		                if (length5 <= 0)
                            goto INSN_181CEBDCC
                        endif

		                T item3 = .Item

		                T item4 = .Item
		                  = .

		                System.Int32 int32 = .Add()
		                local44 += 1

		                System.Int32 length6 = .Length

		                INSN_181CEBDCC:

		                .Clear()
		            endif
                    

		            if (local44 == length6)
		            endif
                    

		            .Dispose()
		        endif
                
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_StealthBush_Environment/Server
	static System.Void Update(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local2 = 0
		ulong local3 = 0

		ProjectM.Gameplay.Scripting.Script_StealthBush_Environment_Data component = game.GetComponent<Unity.Transforms.LocalToWorld>()

		if (component != 0)

		    Unity.Entities.DynamicBuffer`1<ProjectM.Gameplay.Scripting.Script_StealthBush_Environment_HitSpheres> buffer = game.GetBuffer<ProjectM.Gameplay.Scripting.Script_StealthBush_Environment_HitSpheres>()

		    Unity.Transforms.LocalToWorld component2 = game.GetComponent<Unity.Transforms.LocalToWorld>()
		      = component2.
		      = component2.
		      = component2.

		    Unity.Mathematics.float3 position = game.Position
		    System.Int32 2 = 2
		    System.Single single = position.z

		    ..ctor(2) //(Allocator allocator)

		    System.Int32 length = .Length

		    if (length > 0)

		        T item = .Item

		        T item2 = .Item

		        Unity.Collections.NativeArray`1<Unity.Physics.ColliderCastHit> entitiesInSphereWithoutFilter = ProjectM.Scripting.Game/Physics.GetEntitiesInSphereWithoutFilter()

		        if (entitiesInSphereWithoutFilter > 0)
		            System.Void* local15 = entitiesInSphereWithoutFilter.m_Buffer

		            ProjectM.Stealthable component3 = game.GetComponent<Unity.Transforms.LocalToWorld>()

		            if (component3 != 0)

		                .Add()
		            endif
                    
		             += 56

		            if (component3 == 0)
		            endif
                    
		            local3 += 1

		            System.Int32 length2 = .Length
		        endif
                

		        Unity.Entities.DynamicBuffer`1<ProjectM.Gameplay.Scripting.Script_StealthBush_Environment_ActiveStealths> buffer2 = .GetBuffer<ProjectM.Gameplay.Scripting.Script_StealthBush_Environment_ActiveStealths>()

		        System.Int32 length3 = .Length

		        if (length3 <= 0)
                    goto INSN_181CEE26D
                endif

		        System.Int32 length4 = .Length

		        if (length4 <= 0)
                    goto INSN_181CEE117
                endif

		        T item3 = .Item

		        Unity.Entities.Entity item4 = .Item

		        [instruction error - managed method being called is null]

		        if (item4 != 0)
                    goto INSN_181CEE252
                endif
		        local3 += 1

		        System.Int32 length5 = .Length

		        INSN_181CEE117:

		        Unity.Entities.Entity item5 = .Item

		        game.SetComponentImmediate<ProjectM.Stealthable>()

		        if (item5 == 0)
                    goto INSN_181CEE252
                endif

		        Unity.Entities.Entity item6 = .Item

		        System.Int32 int32 = .ApplyModification<System.Int32, ProjectM.ModifiableInt>()
		          = int32.

		        Unity.Entities.Entity item7 = .Item

		        System.Int32 int322 = .Add(local3) //(T elem)

		        Unity.Entities.Entity item8 = .Item

		        game.SetComponentImmediate<ProjectM.Stealthable>()

		        Unity.Entities.DynamicBuffer`1<ProjectM.Gameplay.Scripting.Script_StealthBush_Environment_ActiveStealths> buffer3 = game.GetBuffer<ProjectM.Gameplay.Scripting.Script_StealthBush_Environment_ActiveStealths>()

		        INSN_181CEE252:
		        local3 += 1

		        System.Int32 length6 = .Length

		        INSN_181CEE26D:

		        System.Int32 length7 = .Length

		        System.Int32 length8 = .Length

		        if (length8 <= 0)
                    goto INSN_181CEE325
                endif

		        T item9 = .Item

		        Unity.Entities.Entity item10 = .Item

		        [instruction error - managed method being called is null]

		        if (item10 != 0)
                    goto INSN_181CEE449
                endif
		        local3 += 1

		        System.Int32 length9 = .Length

		        INSN_181CEE325:

		        T item11 = .Item

		        game.SetComponentImmediate<ProjectM.Stealthable>()

		        if (item11 == 0)
                    goto INSN_181CEE449
                endif

		        T item12 = game.Item

		        T item13 = game.Item
		          = .

		        System.Boolean boolean = game.RemoveModification<ProjectM.ModifiableInt>()

		        T item14 = game.Item

		        .RemoveAt(length7) //(Int32 index)

		        game.SetComponentImmediate<ProjectM.Stealthable>()

		        Unity.Entities.DynamicBuffer`1<ProjectM.Gameplay.Scripting.Script_StealthBush_Environment_ActiveStealths> buffer4 = game.GetBuffer<ProjectM.Gameplay.Scripting.Script_StealthBush_Environment_ActiveStealths>()

		        INSN_181CEE449:
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_StealthBush_Environment/Server
	System.Void .ctor()

		base..ctor()
		return


