Type: <Initialize>d__19


	Generated Pseudocode:

	Declaring Type: ProjectM.StunAnalytics/<Initialize>d__19
	System.Void MoveNext()
		ulong local2 = 0
		ulong local3 = 0

		if (constant19 > 1)
		    ulong local5 = 0

		    System.Boolean enabled = ProjectM.StunAnalytics.Enabled

		    System.String string = System.String.Format("StunAnalytics.Initialize called. Enabled: {0}", enabled) //(String format, Object arg0)

		    UnityEngine.Debug.Log(string) //(Object message)
		    ulong local10 = 0

		    System.Boolean enabled2 = ProjectM.StunAnalytics.Enabled

		    if (enabled2 != False)
		        Unity.Services.Core.InitializationOptions initializationOptions = new Unity.Services.Core.InitializationOptions()

		        initializationOptions..ctor()
		        ulong local14 = 0

		        System.String environment = ProjectM.StunAnalytics.Environment

		        Unity.Services.Core.InitializationOptions initializationOptions2 = Unity.Services.Core.Environments.EnvironmentsOptionsExtensions.SetEnvironmentName(initializationOptions, environment) //(InitializationOptions self, String environmentName)
		    else
		    else

		        if (constant19 == 0)
		            System.Runtime.CompilerServices.TaskAwaiter <>u__1 = this.<>u__1
		            ulong local19 = 0
		            this.<>u__1 = local19
		            System.Int64 local20 = 0xFFFFFFFF
		            this.<>1__state = local20
		        else

		            if (constant19 == 1)
		                System.Runtime.CompilerServices.TaskAwaiter`1<System.Collections.Generic.List`1<System.String>> <>u__2 = this.<>u__2
		                ulong local22 = 0
		                this.<>u__2 = local22
		                System.Int64 local23 = 0xFFFFFFFF
		                this.<>1__state = local23
		            else

		                System.Threading.Tasks.Task task = Unity.Services.Core.UnityServices.InitializeAsync(local2) //(InitializationOptions options)

		                System.Runtime.CompilerServices.TaskAwaiter awaiter = task.GetAwaiter()

		                System.Boolean isCompleted = .IsCompleted

		                if (isCompleted == False)
                            goto INSN_181D04F67
                        endif
		            endif
                    

		            .GetResult()
		              = .

		            if (local2 < local31)
		                local2 += local2
		                local2 += 1
		            endif
                    
		              = .

		            System.Runtime.CompilerServices.TaskAwaiter`1<TResult> awaiter2 = .GetAwaiter()

		            System.Boolean isCompleted2 = .IsCompleted

		            if (isCompleted2 == False)
                        goto INSN_181D04F30
                    endif
		        endif
                

		        System.Collections.Generic.List`1<System.String> result = .GetResult()

		        System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		        System.Boolean boolean = .MoveNext()

		        if (boolean == False)
                    goto INSN_181D04EE4
                endif

		        System.Boolean boolean2 = System.String.op_Inequality(local3, "pipl") //(String a, String b)
		         += IAnalyticsService
		        boolean2 += constant54

		        INSN_181D04EE4:

		        .Dispose()

		        if (constant79 != 0)
                    goto INSN_181D050BE
                endif

		        INSN_181D04F30:

		        .AwaitUnsafeOnCompleted<System.Runtime.CompilerServices.TaskAwaiter`1<System.Collections.Generic.List`1<System.String>>, ProjectM.StunAnalytics/<Initialize>d__19>()

		        INSN_181D04F67:

		        .AwaitUnsafeOnCompleted<System.Runtime.CompilerServices.TaskAwaiter, ProjectM.StunAnalytics/<Initialize>d__19>()

		        System.String string2 = System.String.Format("StunAnalytics.Initialize failed with {0}. Reason: {1}", "ConsentCheckException", local46) //(String format, Object arg0, Object arg1)

		        UnityEngine.Debug.LogWarning(string2) //(Object message)
		    endif
            

		    string2.SetResult()
		    return
		     += 8

		    .SetException(local2) //(Exception exception)
		    return
		    throw new System.NullReferenceException()

		    INSN_181D050BE:
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StunAnalytics/<Initialize>d__19
	System.Void SetStateMachine(System.Runtime.CompilerServices.IAsyncStateMachine stateMachine)

		.SetStateMachine(stateMachine) //(IAsyncStateMachine stateMachine)
		return


