Type: FixedTimeLoop


	Generated Pseudocode:

	Declaring Type: ProjectM.FixedTimeLoop
	System.Void .ctor(System.Single timeStep)
		ulong local2 = 0
		this.fixedTimeStep = timeStep
		this.accumulatedTime = local2
		this.timeSteps = local2
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.FixedTimeLoop
	System.Void BeginUpdate()
		ulong local1 = 0

		System.Single deltaTime = UnityEngine.Time.deltaTime
		this.timeSteps = 0
		this.accumulatedTime = deltaTime
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.FixedTimeLoop
	System.Boolean ShouldUpdate()
		System.Single fixedTimeStep = this.fixedTimeStep

		if (fixedTimeStep <= constant1)
		    System.Int32 timeSteps = this.timeSteps
		    System.Int32 local3 = timeSteps + 1
		    this.timeSteps = local3

		    if (timeSteps < 4)
		        this.accumulatedTime = constant1
		        return True
		    endif
            
		    this.accumulatedTime = constant1
		endif
        
		ulong local4 = 0
		return local4


