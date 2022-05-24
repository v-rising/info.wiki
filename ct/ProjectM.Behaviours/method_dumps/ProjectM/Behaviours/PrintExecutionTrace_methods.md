Type: PrintExecutionTrace


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.PrintExecutionTrace
	ProjectM.Behaviours.BehaviourTreeResult Initialize(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)
		ulong local3 = 0
		ProjectM.Behaviours.PrivateField`1<System.Int32> ticksRegister = this.TicksRegister

		context.WriteToBlackboard<System.Int32>(ticksRegister, local3) //(PrivateField`1 register, T value)

		if (this.PrintInitialize != False)
		      = this.
		      = this.
		      = this.

		    System.String string = System.String.Format("Initializing {0}", "Initializing {0}") //(String format, Object arg0)

		    UnityEngine.Debug.Log(string) //(Object message)
		endif
        
		return 2



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.PrintExecutionTrace
	ProjectM.Behaviours.BehaviourTreeResult Tick(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)
		ProjectM.Behaviours.PrivateField`1<System.Int32> ticksRegister = this.TicksRegister

		System.Int32 int32 = context.ReadFromBlackboard<System.Int32>(ticksRegister) //(PrivateField`1 register)
		System.Int32 local5 = int32 + 1

		if (this.PrintTick != False)
		      = this.
		      = this.
		      = this.

		    System.String string = System.String.Format("Tick {0} for {1}", int32, int32) //(String format, Object arg0, Object arg1)

		    UnityEngine.Debug.Log(string) //(Object message)
		endif
        
		ProjectM.Behaviours.PrivateField`1<System.Int32> ticksRegister2 = this.TicksRegister

		context.WriteToBlackboard<System.Int32>(ticksRegister2, local5) //(PrivateField`1 register, T value)
		return 2



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.PrintExecutionTrace
	System.Void Abort(ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData)

		if (this.PrintAbort != False)
		    ProjectM.Behaviours.PrivateField`1<System.Int32> ticksRegister = this.TicksRegister

		    System.Int32 int32 = context.ReadFromBlackboard<System.Int32>(ticksRegister) //(PrivateField`1 register)
		      = this.
		      = this.
		      = this.

		    System.String string = System.String.Format("Aborting {0}, after {1} ticks", int32, int32) //(String format, Object arg0, Object arg1)

		    UnityEngine.Debug.Log(string) //(Object message)
		endif
        
		return


