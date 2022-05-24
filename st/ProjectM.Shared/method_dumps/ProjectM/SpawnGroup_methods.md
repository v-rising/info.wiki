Type: SpawnGroup


	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnGroup
	System.Void OnCreate()

		base.OnCreate()
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.ComponentType[] local3 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.SpawnTag>()
		local3[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.Exclude<ProjectM.DisabledWaitingForSync>()
		local3[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.Exclude<ProjectM.DisabledWaitingForTransform>()
		local3[2] = componentType3
		System.Int32 2 = 2

		Unity.Entities.EntityQueryDesc entityQueryDesc = SystemUtilities.CreateEntityQueryDesc(2, local3) //(EntityQueryOptions options, ComponentType[] componentTypes)

		if (entityQueryDesc != 0)

		    if (entityQueryDesc == 0)
                goto INSN_180BD73F1
            endif
		endif
        
		local2[0] = entityQueryDesc

		[instruction error - managed method being called is null]
		this._QuerySpawned = constant31
		Unity.Entities.EntityQueryDesc[] local10 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.ComponentType[] local11 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<Unity.Entities.SpawnTag>()
		local11[0] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadWrite<ProjectM.DisabledDueToNoPlayersInRange>()
		local11[1] = componentType5
		System.Int32 2 = 2

		Unity.Entities.EntityQueryDesc entityQueryDesc2 = SystemUtilities.CreateEntityQueryDesc(2, local11) //(EntityQueryOptions options, ComponentType[] componentTypes)

		if (entityQueryDesc2 == 0)
            goto INSN_180BD7346
        endif

		if (entityQueryDesc2 == 0)
            goto INSN_180BD7431
        endif

		INSN_180BD7346:
		local10[0] = entityQueryDesc2

		[instruction error - managed method being called is null]
		this._QueryDisabled = constant48

		Unity.Entities.World world = base.World

		ProjectM.SpawnBarrier existingSystem = world.GetExistingSystem<ProjectM.SpawnBarrier>()
		this._SpawnBarrier = existingSystem
		throw new System.NullReferenceException()

		INSN_180BD73F1:

		INSN_180BD7431:



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnGroup
	System.Void PlaybackSpawnBarrier()
		ProjectM.SpawnBarrier _SpawnBarrier = this._SpawnBarrier

		_SpawnBarrier.Enabled = True
		ProjectM.SpawnBarrier _SpawnBarrier2 = this._SpawnBarrier

		_SpawnBarrier2.Update()
		ProjectM.SpawnBarrier _SpawnBarrier3 = this._SpawnBarrier
		ulong local6 = 0

		_SpawnBarrier3.Enabled = local6
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnGroup
	System.Void UpdateGroup()
		ulong local2 = 0
		ulong local3 = 0
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .ToEntityArray()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		.RemoveComponent<Unity.Entities.Disabled>()

		base.OnUpdate()

		while (local3 < )

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    System.Boolean boolean = .RemoveComponent<Unity.Entities.SpawnTag>()
		    local3 += 1
		endwhile
        
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray2 = .ToEntityArray()

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		.AddComponent<Unity.Entities.Disabled>()
		ProjectM.SpawnBarrier _SpawnBarrier = this._SpawnBarrier

		_SpawnBarrier.Enabled = True
		ProjectM.SpawnBarrier _SpawnBarrier2 = this._SpawnBarrier

		_SpawnBarrier2.Update()
		ProjectM.SpawnBarrier _SpawnBarrier3 = this._SpawnBarrier
		ulong local23 = 0

		_SpawnBarrier3.Enabled = local23
		local3 += 1
		throw new System.MissingMethodException()

		if (constant29 != 0)
            goto INSN_180BD7850
        endif

		if (local3 == 0)
            goto INSN_180BD7817
        endif
		System.Int32 -1 = 4294967295

		if ( != 139)
            goto INSN_180BD7817
        endif

		INSN_180BD7817:
		throw new System.MissingMethodException()

		if (constant36 != 0)
            goto INSN_180BD785B
        endif
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_180BD7850:

		INSN_180BD785B:



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnGroup
	System.Void OnUpdate()
		ProjectM.SpawnBarrier _SpawnBarrier = this._SpawnBarrier

		_SpawnBarrier.Enabled = True
		ProjectM.SpawnBarrier _SpawnBarrier2 = this._SpawnBarrier

		_SpawnBarrier2.Update()
		ProjectM.SpawnBarrier _SpawnBarrier3 = this._SpawnBarrier
		ulong local6 = 0

		_SpawnBarrier3.Enabled = local6
		ulong local7 = 0

		this.UpdateGroup()
		local7 += 1

		System.Boolean isEmptyIgnoreFilter = .IsEmptyIgnoreFilter

		if (isEmptyIgnoreFilter != False)
		    return

		    System.String string = System.String.Format("Update the SpawnGroup recursively {0} times!", isEmptyIgnoreFilter) //(String format, Object arg0)

		    UnityEngine.Debug.LogError(string) //(Object message)
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnGroup
	System.Void .ctor()

		if (constant1 == 0)
		endif
        

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SpawnGroup
	System.Void OnCreateForCompiler()

		base..ctor()
		return


