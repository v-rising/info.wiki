Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_DamageZone_SingleTarget/Server
	static System.Void Update(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self)
		ulong local2 = 0
		ulong local3 = 0

		Unity.Transforms.LocalToWorld component = .GetComponent<Unity.Transforms.LocalToWorld>()
		  = component.
		  = component.
		  = component.

		Unity.Mathematics.float3 position = .Position
		System.Single single = position.z

		System.Boolean boolean = game.TryGetComponent<ProjectM.EntityOwner>()

		ProjectM.Gameplay.Scripting.Script_DamageZone_SingleTarget_Shared component2 = game.GetComponent<ProjectM.Gameplay.Scripting.Script_DamageZone_SingleTarget_Shared>()

		Unity.Collections.NativeArray`1<Unity.Physics.ColliderCastHit> entitiesInSphereWithoutFilter = ProjectM.Scripting.Game/Physics.GetEntitiesInSphereWithoutFilter()

		Unity.Entities.DynamicBuffer`1<ProjectM.Gameplay.Scripting.Script_DamageZone_SingleTarget_HitTarget> buffer = game.GetBuffer<ProjectM.Gameplay.Scripting.Script_DamageZone_SingleTarget_HitTarget>()

		Unity.Entities.DynamicBuffer`1<ProjectM.Gameplay.Scripting.Script_DamageZone_SingleTarget_HitConditions> buffer2 = game.GetBuffer<ProjectM.Gameplay.Scripting.Script_DamageZone_SingleTarget_HitConditions>()

		System.Int32 length = .Length

		if (length > 0)

		    T item = .Item
		      = .

		    if (constant32 <= constant38)

		        .set_Item(local3, local3) //(Int32 index, T value)

		        if (single > 0)
		              = game.

		            System.Boolean boolean2 = .CheckCondition()

		            if (boolean2 != False)

		                System.Int32 length2 = .Length

		                if (length2 > 0)

		                    T item2 = .Item
		                      = .

		                    if ( == local3)

		                        [instruction error - managed method being called is null]

		                        if (item2 != 0)
                                    goto INSN_18345643C
                                endif
		                    endif
                            
		                    local3 += 1

		                    System.Int32 length3 = .Length
		                endif
                        

		                game.CreateGameplayEvent()

		                System.Int32 int32 = .Add()

		                INSN_18345643C:
		            endif
                    
		            local3 += 1
		        endif
                

		        [instruction error - managed method being called is null]

		        if (item == 0)
                    goto INSN_183456547
                endif

		        game.CreateGameplayEvent()

		        System.Int32 length4 = .Length

		        T item3 = .Item

		        if ( != local3)
                    goto INSN_183456527
                endif

		        T item4 = .Item
		          = .

		        [instruction error - managed method being called is null]

		        if (item4 == 0)
                    goto INSN_183456527
                endif

		        .RemoveAt(length4) //(Int32 index)

		        INSN_183456527:
		    else

		        .set_Item(local3, local3) //(Int32 index, T value)
		    endif
            
		    local3 += 1

		    System.Int32 length5 = .Length
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_DamageZone_SingleTarget/Server
	System.Void .ctor()

		base..ctor()
		return


