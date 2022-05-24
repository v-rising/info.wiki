Type: DestroyDuplicateBuffsSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.DestroyDuplicateBuffsSystem
	System.Void OnCreate()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._DebugSingletonAccessor = constant11

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor2 = SingletonAccessor`1.Create()
		this._WorldFrame = constant15
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.SpawnTag>()
		local7[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Buff>()
		local7[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.PrefabGUID>()
		local7[2] = componentType3

		[instruction error - managed method being called is null]
		this._Query = constant26

		base.RequireForUpdate()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DestroyDuplicateBuffsSystem
	System.Void OnDestroy()

		.Dispose()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DestroyDuplicateBuffsSystem
	System.Void OnUpdate()
		ulong local2 = 0
		ulong local3 = 0
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .ToEntityArray()

		System.Boolean boolean = .HasSingleton()

		ProjectM.WorldFrame singleton = .GetSingleton()

		Unity.Entities.World world = base.World

		Unity.Core.TimeData time = world.Time

		if (local3 < constant42)

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    System.Boolean boolean2 = EntityManagerExtensions.TryGetComponentData<ProjectM.Buff>()

		    if (boolean2 != False)

		        Unity.Entities.EntityManager entityManager2 = base.EntityManager

		        System.Boolean boolean3 = EntityManagerExtensions.TryGetComponentData<ProjectM.PrefabGUID>()

		        if (boolean3 != False)

		            if (local2 == 0)

		                Unity.Entities.EntityManager entityManager3 = base.EntityManager

		                System.Boolean boolean4 = EntityManagerExtensions.TryGetComponentData<ProjectM.PrefabGUID>(entityManager3, local2, local3) //(EntityManager entityManager, Entity entity, T& component)
		                System.Object[] local22 = new System.Object[8]
		                local22[0] = local22
		                local22[1] = local6

		                Unity.Entities.EntityManager entityManager4 = base.EntityManager

		                System.String debugName = UnsafeEntityManagerUtility.GetDebugName()
		                local22[2] = debugName
		                local22[3] = local27
		                local22[4] = local28
		                local22[5] = local29

		                Unity.Entities.EntityManager entityManager5 = base.EntityManager

		                System.String debugName2 = UnsafeEntityManagerUtility.GetDebugName(entityManager5, local2) //(EntityManager entityManager, Entity entity)
		                local22[6] = debugName2
		                local22[7] = local34

		                System.String string = System.String.Format("A buff was not created by calling BuffUtility.TrySpawnBuff. Buff: {0}:{1} ({2}: {3}) Target: {4}:{5} ({6}: {7})", local22) //(String format, Object[] args)

		                UnityEngine.Debug.LogError(string) //(Object message)
		            endif
                    

		            Unity.Entities.EntityManager entityManager6 = base.EntityManager

		            System.Boolean boolean5 = EntityManagerExtensions.TryGetComponentData<ProjectM.Buffable>(entityManager6, local2, local2) //(EntityManager entityManager, Entity entity, T& component)

		            if (boolean5 == False)
                        goto INSN_182E58772
                    endif
		            ulong local42 = 0

		            Unity.Entities.EntityManager entityManager7 = base.EntityManager

		            System.Boolean boolean6 = .HasComponent<ProjectM.BuffCategory>()

		            if (boolean6 == False)
                        goto INSN_182E5764E
                    endif

		            Unity.Entities.EntityManager entityManager8 = base.EntityManager

		            ProjectM.BuffCategory componentData = .GetComponentData<ProjectM.BuffCategory>()
		            System.Boolean keepOldest = componentData.KeepOldest

		            ..ctor()

		            INSN_182E5764E:
		            local3 += 1

		            while (local3 < )

		                Unity.Entities.EntityManager entityManager9 = base.EntityManager

		                System.Boolean boolean7 = EntityManagerExtensions.TryGetComponentData<ProjectM.Buff>()

		                if (boolean7 == False)
                            goto INSN_182E5876A
                        endif

		                [instruction error - managed method being called is null]

		                if (boolean7 == False)
                            goto INSN_182E5876A
                        endif

		                Unity.Entities.EntityManager entityManager10 = base.EntityManager

		                System.Boolean boolean8 = EntityManagerExtensions.TryGetComponentData<ProjectM.PrefabGUID>()

		                if (boolean8 == False)
                            goto INSN_182E5876A
                        endif

		                [instruction error - managed method being called is null]

		                if (boolean8 != False)
                            goto INSN_182E5804B
                        endif

		                if ( == boolean8)
                            goto INSN_182E5804B
                        endif

		                T value = .Value

		                if ( <= constant112)
                            goto INSN_182E5804B
                        endif
		                ulong local58 = 0

		                Unity.Entities.EntityManager entityManager11 = base.EntityManager

		                System.Boolean boolean9 = .HasComponent<ProjectM.BuffCategory>()

		                if (boolean9 != False)

		                    Unity.Entities.EntityManager entityManager12 = base.EntityManager

		                    ProjectM.BuffCategory componentData2 = .GetComponentData<ProjectM.BuffCategory>()
		                    System.Boolean keepOldest2 = componentData2.KeepOldest

		                    ..ctor()
		                endif
                        

		                if ( == 0)
                            goto INSN_182E5804B
                        endif

		                T value2 = .Value

		                T value3 = .Value

		                if ( <= constant129)
                            goto INSN_182E5804B
                        endif

		                T value4 = .Value

		                T value5 = .Value

		                if ( <= constant136)
                            goto INSN_182E5804B
                        endif

		                T value6 = .Value
		                  = .

		                if (value6 != 0)
                            goto INSN_182E57C91
                        endif

		                T value7 = .Value

		                T value8 = .Value

		                if (boolean == False)
                            goto INSN_182E57E9D
                        endif
		                System.Object[] local73 = new System.Object[5]

		                Unity.Entities.World world2 = base.World
		                local73[0] = local76
		                local73[1] = singleton
		                local73[2] = singleton

		                Unity.Entities.EntityManager entityManager13 = base.EntityManager

		                System.String debugName3 = UnsafeEntityManagerUtility.GetDebugName()
		                local73[3] = debugName3
		                local73[4] = debugName3

		                if (debugName3 == 0)
                            goto INSN_182E57C6A
                        endif
		                System.Object[] local81 = new System.Object[5]

		                Unity.Entities.World world3 = base.World
		                local81[0] = local84
		                local81[1] = singleton
		                local81[2] = singleton

		                Unity.Entities.EntityManager entityManager14 = base.EntityManager

		                System.String debugName4 = UnsafeEntityManagerUtility.GetDebugName()
		                local81[3] = debugName4
		                local81[4] = debugName4

		                System.String string2 = System.String.Format("{0} BUFF_SPAWN_DENIED (otherBuffCategory.Value.Level < newBuffCategory.Value.Level) (f: {1}, t: {2}): {3} ({4})", local81) //(String format, Object[] args)

		                UnityEngine.Debug.Log(string2) //(Object message)

		                INSN_182E57C6A:

		                Unity.Entities.EntityManager entityManager15 = base.EntityManager

		                .DestroyEntity()
		                local3 += 1
		            endwhile
                    
		            goto INSN_182E58C42
                    

		            T value9 = .Value

		            T value10 = .Value

		            if ( >= constant202)
                        goto INSN_182E57EC4
                    endif

		            if (debugName3 == 0)
                        goto INSN_182E57E9D
                    endif
		            System.Object[] local97 = new System.Object[5]

		            Unity.Entities.World world4 = base.World
		            local97[0] = local100
		            local97[1] = singleton
		            local97[2] = singleton

		            Unity.Entities.EntityManager entityManager16 = base.EntityManager

		            System.String debugName5 = UnsafeEntityManagerUtility.GetDebugName()
		            local97[3] = debugName5
		            local97[4] = debugName5

		            System.String string3 = System.String.Format("{0} BUFF_SPAWN_DENIED (otherBuffCategory.Value.Level < newBuffCategory.Value.Level) (f: {1}, t: {2}): {3} ({4})", local97) //(String format, Object[] args)

		            UnityEngine.Debug.Log(string3) //(Object message)

		            INSN_182E57E9D:

		            Unity.Entities.EntityManager entityManager17 = base.EntityManager

		            .DestroyEntity()
		            local3 += 1

		            INSN_182E57EC4:

		            if (boolean == False)
                        goto INSN_182E57C6A
                    endif
		            System.Object[] local111 = new System.Object[5]

		            Unity.Entities.World world5 = base.World
		            local111[0] = local114
		            local111[1] = singleton
		            local111[2] = singleton

		            Unity.Entities.EntityManager entityManager18 = base.EntityManager

		            System.String debugName6 = UnsafeEntityManagerUtility.GetDebugName()
		            local111[3] = debugName6
		            local111[4] = debugName6

		            System.String string4 = System.String.Format("{0} BUFF_SPAWN_DENIED (otherBuffCategory.Value.Level >= newBuffCategory.Value.Level) (f: {1}, t: {2}): {3} ({4})", local111) //(String format, Object[] args)

		            INSN_182E5804B:

		            Unity.Entities.EntityManager entityManager19 = base.EntityManager

		            System.Boolean boolean10 = .HasComponent<ProjectM.Knockback>()

		            if (boolean10 == False)
                        goto INSN_182E58460
                    endif

		            Unity.Entities.EntityManager entityManager20 = base.EntityManager

		            System.Boolean boolean11 = .HasComponent<ProjectM.Knockback>()

		            if (boolean11 == False)
                        goto INSN_182E58460
                    endif

		            Unity.Entities.EntityManager entityManager21 = base.EntityManager

		            ProjectM.Knockback componentData3 = .GetComponentData<ProjectM.Knockback>()

		            Unity.Entities.EntityManager entityManager22 = base.EntityManager

		            ProjectM.Knockback componentData4 = .GetComponentData<ProjectM.Knockback>()

		            if (boolean == False)
                        goto INSN_182E57C6A
                    endif
		            System.Object[] local133 = new System.Object[5]

		            Unity.Entities.World world6 = base.World
		            local133[0] = local136
		            local133[1] = singleton
		            local133[2] = singleton

		            Unity.Entities.EntityManager entityManager23 = base.EntityManager

		            System.String debugName7 = UnsafeEntityManagerUtility.GetDebugName()
		            local133[3] = debugName7
		            local133[4] = debugName7

		            System.String string5 = System.String.Format("{0} BUFF_SPAWN_DENIED (otherKnockback.Importance >= knockback.Importance) (f: {1}, t: {2}): {3} ({4})", local133) //(String format, Object[] args)

		            if (boolean == False)
                        goto INSN_182E57E9D
                    endif
		            System.Object[] local143 = new System.Object[5]

		            Unity.Entities.World world7 = base.World
		            local143[0] = local146
		            local143[1] = singleton



	Generated Pseudocode:

	Declaring Type: ProjectM.DestroyDuplicateBuffsSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DestroyDuplicateBuffsSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


