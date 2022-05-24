Type: ServerInitializationSystemGroup


	Generated Pseudocode:

	Declaring Type: ProjectM.ServerInitializationSystemGroup
	System.Void .ctor()

		base..ctor()
		System.Diagnostics.Stopwatch stopwatch = new System.Diagnostics.Stopwatch()

		stopwatch..ctor()
		this._Timer = stopwatch
		System.Diagnostics.Stopwatch _Timer = this._Timer

		_Timer.Start()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerInitializationSystemGroup
	System.Void OnUpdate()
		System.Diagnostics.Stopwatch _Timer = this._Timer

		System.TimeSpan elapsed = _Timer.Elapsed

		System.Double totalSeconds = .TotalSeconds

		if (_Timer > 0)

		    base.OnUpdate()
		    Unity.Entities.IFixedRateManager FixedRateManager = this.<FixedRateManager>k__BackingField

		    if (FixedRateManager != 0)
		    endif
            
		    System.Diagnostics.Stopwatch _Timer2 = this._Timer

		    System.TimeSpan elapsed2 = _Timer2.Elapsed

		    System.Double totalSeconds2 = .TotalSeconds
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServerInitializationSystemGroup
	System.Void OnCreateForCompiler()

		base..ctor()
		return


