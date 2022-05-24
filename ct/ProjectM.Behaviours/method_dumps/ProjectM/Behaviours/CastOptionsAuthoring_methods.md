Type: CastOptionsAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.CastOptionsAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		System.Exception exception = new System.Exception()

		exception..ctor("We don't support traditional conversion outside of editor no longer.") //(String message)



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.CastOptionsAuthoring
	System.Boolean TryGetStateBufferElement(Unity.Entities.DynamicBuffer`1<ProjectM.Behaviours.CastOptionStateBuffer> buffer, ProjectM.Behaviours.CastOptionStateBuffer& result)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0

		Unity.Collections.NativeArray`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    T current = .Current
		      = .
		    ProjectM.Behaviours.GenericEnemyState state = this.State

		    if ( == state)
		        result.Entity.Version = local6
		        local4 += 1
		    else
		        local4 += 1
		    endif
            

		    .Dispose()

		    if (constant18 != 0)
                goto INSN_1828345B5
            endif

		    if (local4 == 0)
                goto INSN_182834594
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 77)
                goto INSN_182834594
            endif

		    INSN_182834594:
		    ulong local13 = 0
		    return local13

		    INSN_1828345B5:



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.CastOptionsAuthoring
	System.Void .ctor()
		this.State = 8
		ProjectM.Behaviours.CastOptionsAuthoring/CastOptionGroupArray castOptionGroupArray = new ProjectM.Behaviours.CastOptionsAuthoring/CastOptionGroupArray()

		castOptionGroupArray..ctor()
		this.CastOptionGroups = castOptionGroupArray

		base..ctor()
		return


