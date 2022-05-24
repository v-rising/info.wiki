Type: Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BouncingProjectile/Server
	static System.Void BouncingProjectileHit(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, ProjectM.GameplayEvent& gameplayEvent)

		ProjectM.Gameplay.Scripting.Script_BouncingProjectile_DataServer component = .GetComponent<ProjectM.Gameplay.Scripting.Script_BouncingProjectile_DataServer>()
		  = component.
		  = component.
		  = component.
		  = component.
		  = component.
		  = component.

		[instruction error - managed method being called is null]

		if (component != 0)

		    System.Boolean boolean = game.TryGetComponent<ProjectM.PrefabGUID>()

		    if (boolean != False)

		        Unity.Entities.Entity prefabEntity = game.GetPrefabEntity()
		    endif
            

		    if (TryGetComponent >= component)
                goto INSN_1836DA456
            endif
		     += 1

		    [instruction error - managed method being called is null]

		    if (component == 0)
                goto INSN_1836DA451
            endif

		    ProjectM.Gameplay.Scripting.Script_BouncingProjectile/Server.TrySpawnBouncingProjectile()

		    INSN_1836DA451:

		    ProjectM.Gameplay.Scripting.Script_BouncingProjectile/Server.SpawnDelayBuff()

		    INSN_1836DA456:
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BouncingProjectile/Server
	static System.Void SpawnDelayBuff(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, Unity.Entities.Entity target, ProjectM.Gameplay.Scripting.BouncingProjectileData settings)
		ulong local4 = 0
		ulong local5 = 0

		game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_BouncingProjectile_Delay_DataServer>()
		ProjectM.Gameplay.Scripting.TieBreakerType tieBreakerType = settings.TieBreakerType
		System.Single healModifierPerBounce = settings.HealModifierPerBounce

		System.Boolean boolean = .CheckConditionGroup()

		if (boolean != False)
		    System.Int32 targetFilterConditionId = settings.TargetFilterConditionId
		    ProjectM.Gameplay.Scripting.TieBreakerType tieBreakerType2 = settings.TieBreakerType
		    System.Single healModifierPerBounce2 = settings.HealModifierPerBounce

		    Unity.Entities.Entity prefabEntity = game.GetPrefabEntity()
		    System.Int32 targetFilterConditionId2 = settings.TargetFilterConditionId
		    System.Single healModifierPerBounce3 = settings.HealModifierPerBounce
		    ProjectM.Gameplay.Scripting.TieBreakerType tieBreakerType3 = settings.TieBreakerType

		    System.Boolean boolean2 = game.TryInstantiateBuffEntityImmediate()

		    if (boolean2 != False)

		        System.Boolean boolean3 = game.HasComponent<ProjectM.Gameplay.Scripting.Script_BouncingProjectile_Delay_DataServer>(prefabEntity) //(Entity entity)

		        if (boolean3 != False)
		            ProjectM.Gameplay.Scripting.TieBreakerType tieBreakerType4 = settings.TieBreakerType
		            System.Int32 targetFilterConditionId3 = settings.TargetFilterConditionId
		            System.Single healModifierPerBounce4 = settings.HealModifierPerBounce

		            game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_BouncingProjectile_Delay_DataServer>()
		        endif
                

		        game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_BouncingProjectile_Delay_DataServer>()

		        if (boolean3 == False)
                    goto INSN_1836E268E
                endif

		        game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_BouncingProjectile_Delay_DataServer>()

		        if (boolean3 == False)
                    goto INSN_1836E268E
                endif

		        System.Int32 length = game.Length

		        if (length <= 0)
                    goto INSN_1836E268E
                endif

		        T item = game.Item
		          = .
		          = .
		          = .

		        System.Int32 int32 = game.Add()
		        local5 += 1

		        System.Int32 length2 = game.Length

		        INSN_1836E268E:

		        game.SetComponentImmediate<ProjectM.Gameplay.Scripting.Script_BouncingProjectile_Delay_DataServer>()

		        if (length2 == 0)
                    goto INSN_1836E26CA
                endif

		        game.SetComponentImmediate<ProjectM.LifeTime>()
		    endif
            
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BouncingProjectile/Server
	static System.Void TrySpawnBouncingProjectile(ProjectM.Scripting.ServerGameManager& game, ProjectM.Scripting.SelfServer& self, Unity.Entities.Entity target, ProjectM.Gameplay.Scripting.BouncingProjectileData settings)
		ulong local4 = 0

		System.Boolean boolean = game.TryGetBuffer<ProjectM.HitTrigger>()

		if (boolean != False)

		    ..ctor()
		    System.Single bounceRadius = settings.BounceRadius

		    Unity.Collections.NativeArray`1<ProjectM.Scripting.HitResult> entitiesInSphere = ProjectM.Scripting.Game/Physics.GetEntitiesInSphere()

		    System.Boolean boolean2 = game.TryGetBuffer<ProjectM.HitTrigger>()

		    if (boolean2 > False)

		        [instruction error - managed method being called is null]

		        if (boolean2 == False)

		            System.Boolean boolean3 = game.TryGetBuffer<ProjectM.HitTrigger>()

		            if (boolean3 != False)
		                ulong local19 = 0

		                System.Int32 length = game.Length

		                if (length > 0)

		                    T item = game.Item
		                      = .

		                    [instruction error - managed method being called is null]

		                    if (item != 0)
                                goto INSN_1836ED37D
                            endif
		                    local19 += 1

		                    System.Int32 length2 = game.Length
		                endif
                        
		                ProjectM.Gameplay.Scripting.TieBreakerType tieBreakerType = settings.TieBreakerType

		                System.Boolean boolean4 = .CheckConditionGroup()

		                if (boolean4 == False)
                            goto INSN_1836ED37D
                        endif
		                ProjectM.Gameplay.Scripting.TieBreakerType tieBreakerType2 = settings.TieBreakerType

		                if (tieBreakerType2 == constant75)
                            goto INSN_1836ED2E7
                        endif

		                if (tieBreakerType2 == constant75)
                            goto INSN_1836ED2B2
                        endif

		                if (tieBreakerType2 != constant76)
                            goto INSN_1836ED330
                        endif

		                System.Boolean boolean5 = game.TryGetBuffer<ProjectM.HitTrigger>()

		                if (boolean5 == False)
                            goto INSN_1836ED330
                        endif
		                ulong local33 = 0

		                [instruction error - managed method being called is null]

		                INSN_1836ED2B2:

		                System.Boolean boolean6 = game.TryGetBuffer<ProjectM.HitTrigger>()

		                if (boolean6 == False)
                            goto INSN_1836ED330
                        endif

		                INSN_1836ED2E7:

		                INSN_1836ED330:

		                .Add(local33) //(T& value)
		            endif
                    
		             += 20

		            if (boolean6 == False)
		            endif
                    

		            Unity.Collections.NativeSortExtension.Sort<ProjectM.Gameplay.Scripting.Script_BouncingProjectile/BounceTarget, ProjectM.Gameplay.Scripting.Script_BouncingProjectile/BounceTargetSorter>()
		            ulong local37 = 0

		            System.Int32 length3 = .Length

		            if (local37 >= length3)
                        goto INSN_1836EDD65
                    endif

		            T item2 = .Item
		            ulong local40 = 0

		            Unity.Entities.Entity prefabEntity = game.GetPrefabEntity(local4) //(PrefabGUID prefabGuid)

		            Unity.Entities.Entity entity = game.InstantiateEntityDeferred()
		            System.Single bounceRadiusModifierPerBounce = settings.BounceRadiusModifierPerBounce
		            System.Single local46 = bounceRadiusModifierPerBounce * settings.BounceRadius
		            settings.BounceRadius = local46

		            System.Boolean boolean7 = game.TryGetBuffer<ProjectM.HitTrigger>(prefabEntity, local40) //(Entity entity, DynamicBuffer`1& output)

		            if (boolean7 == False)
                        goto INSN_1836ED569
                    endif

		            [instruction error - managed method being called is null]

		            if (boolean7 != False)
                        goto INSN_1836ED4DE
                    endif
		            settings.ProjectilePrefab = boolean7

		            INSN_1836ED4DE:

		            [instruction error - managed method being called is null]

		            if (boolean7 != False)
                        goto INSN_1836ED4FF
                    endif
		            settings.DelayBuffPrefab = boolean7

		            INSN_1836ED4FF:
		            System.Int32 targetFilterConditionId = settings.TargetFilterConditionId

		            game.SetComponentDeferred<ProjectM.Gameplay.Scripting.Script_BouncingProjectile_DataServer>(entity, local40) //(Entity entity, T component)

		            INSN_1836ED569:

		            System.Boolean boolean8 = game.HasComponent<ProjectM.GetOwnerTranslationOnSpawn>(prefabEntity) //(Entity entity)

		            if (boolean8 == False)
                        goto INSN_1836ED598
                    endif

		            INSN_1836ED598:

		            System.Boolean boolean9 = game.HasComponent<ProjectM.GetOwnerRotation>(prefabEntity) //(Entity entity)

		            if (boolean9 == False)
                        goto INSN_1836ED5C0
                    endif

		            INSN_1836ED5C0:

		            System.Boolean boolean10 = game.TryGetBuffer<ProjectM.HitTrigger>()

		            if (boolean10 == False)
                        goto INSN_1836ED72C
                    endif

		            game.RemoveComponent<ProjectM.GetOwnerRotation>()
		              = boolean10.

		            .RemoveComponent<ProjectM.GetOwnerRotation>()

		            game.SetComponentDeferred<Unity.Transforms.Rotation>()

		            INSN_1836ED72C:

		            System.Boolean boolean11 = game.HasComponent<Unity.Transforms.Translation>(prefabEntity) //(Entity entity)

		            if (boolean11 == False)
                        goto INSN_1836ED770
                    endif

		            game.SetComponentDeferred<Unity.Transforms.Translation>()

		            INSN_1836ED770:

		            System.Boolean boolean12 = game.TryGetBuffer<ProjectM.HitTrigger>()

		            if (boolean12 == False)
                        goto INSN_1836ED7EB
                    endif

		            game.SetComponentDeferred<ProjectM.Projectile>()

		            INSN_1836ED7EB:

		            System.Boolean boolean13 = game.TryGetBuffer<ProjectM.HitTrigger>()

		            if (boolean13 == False)
                        goto INSN_1836ED83C
                    endif

		            game.SetComponentDeferred<ProjectM.LastTranslation>()

		            INSN_1836ED83C:

		            System.Boolean boolean14 = game.TryGetBuffer<ProjectM.DealDamageOnGameplayEvent>()

		            if (boolean14 == False)
                        goto INSN_1836EDA4F
                    endif
		            ulong local65 = 0

		            if (boolean14 <= False)
                        goto INSN_1836ED8AB
                    endif
		            local65 += 1

		            INSN_1836ED8AB:

		            .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		            [instruction error - managed method being called is null]
		            ulong local68 = 0

		            System.Int32 length4 = .Length

		            if (length4 <= 0)
                        goto INSN_1836EDA48
                    endif

		            T item3 = .Item
		              = .
		              = .
		              = .
		              = .
		              = .
		              = .
		              = .

		            System.Int32 int32 = .Add()
		            local68 += 1

		            System.Int32 length5 = .Length

		            INSN_1836EDA48:

		            INSN_1836EDA4F:

		            System.Boolean boolean15 = game.TryGetBuffer<ProjectM.HealOnGameplayEvent>()

		            if (boolean15 == False)
                        goto INSN_1836EDBD9
                    endif
		            ulong local74 = 0

		            if (boolean15 <= False)
                        goto INSN_1836EDABB
                    endif
		            local74 += 1

		            INSN_1836EDABB:

		            .AssertEntitySpawnedWithinECB(entity) //(Entity entity)

		            [instruction error - managed method being called is null]
		            ulong local77 = 0

		            System.Int32 length6 = .Length

		            if (length6 <= 0)
                        goto INSN_1836EDBD9
                    endif

		            T item4 = .Item
		              = .

		            .set_Item(local77, local77) //(Int32 index, T value)

		            System.Int32 int322 = .Add(local77) //(T elem)
		            local77 += 1

		            System.Int32 length7 = .Length

		            INSN_1836EDBD9:

		            game.AppendToBufferDeferred<ProjectM.HitTrigger>()

		            System.Boolean boolean16 = game.TryGetBuffer<ProjectM.HitTrigger>()

		            if (boolean16 == False)
                        goto INSN_1836EDD4A
                    endif
		            ulong local85 = 0

		            System.Int32 length8 = game.Length

		            if (length8 <= 0)
                        goto INSN_1836EDD4A
                    endif

		            T item5 = game.Item
		              = .
		              = .
		              = .

		            game.AppendToBufferDeferred<ProjectM.HitTrigger>(entity, local85) //(Entity entity, T element)
		            local85 += 1

		            System.Int32 length9 = game.Length

		            INSN_1836EDD4A:
		            local68 += 1

		            INSN_1836EDD65:

		            .Dispose()
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_BouncingProjectile/Server
	System.Void .ctor()

		base..ctor()
		return


