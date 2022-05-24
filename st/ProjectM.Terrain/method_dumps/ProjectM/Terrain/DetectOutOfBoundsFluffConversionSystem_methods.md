Type: DetectOutOfBoundsFluffConversionSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.DetectOutOfBoundsFluffConversionSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0

		Unity.Entities.World world = base.World

		ProjectM.Terrain.BeginFluffConversionSystem existingSystem = world.GetExistingSystem<ProjectM.Terrain.BeginFluffConversionSystem>()
		System.Collections.Generic.List`1<ProjectM.Terrain.FluffConversionContext> fluffConversionContexts = existingSystem.FluffConversionContexts

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		      = local1.
		      = local1.
		      = local1.
		      = local1.
		    ulong local16 = 0

		    [instruction error - managed method being called is null]
		      = local1.
		      = local1.
		    ulong local18 = 0

		    Unity.Jobs.JobHandle jobHandle = Unity.Jobs.IJobParallelForExtensions.Schedule<ProjectM.Terrain.DetectOutOfBoundsFluffConversionSystem/FilterFluffJob>()

		    .Complete()
		endif
        

		.Dispose()

		if (local24 != 0)
            goto INSN_1818101BB
        endif
		return
		throw new System.NullReferenceException()

		INSN_1818101BB:



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.DetectOutOfBoundsFluffConversionSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.DetectOutOfBoundsFluffConversionSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


