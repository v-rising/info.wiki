Type: FlowConditionFunctions


	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.FlowConditionFunctions
	static System.Boolean EvaluateConditions(Stunlock.Sequencer.ConditionsEvaluationMode evaluationMode, Unity.Entities.BlobArray`1<Stunlock.Sequencer.ConditionNew>& conditions, Stunlock.Sequencer.Blackboard& blackboard)
		ulong local3 = 0

		if ( > local3)
		    ulong local4 = 0

		    Stunlock.Sequencer.ConditionNew item = conditions.Item

		    if (constant11 == 1)

		        System.Single single = .Read<System.Single>()

		        System.Single single2 = .Read<System.Single>()

		        System.Boolean boolean = Stunlock.Sequencer.FlowConditionFunctions.DoComparison()
		    else

		        if (constant11 == 5)

		            System.Int32 int32 = .Read<System.Int32>()

		            System.Int32 int322 = .Read<System.Int32>()

		            System.Boolean boolean2 = Stunlock.Sequencer.FlowConditionFunctions.DoComparison()
		        else

		            if (constant11 == 11)

		                System.Boolean boolean3 = .Read<System.Boolean>()

		                System.Boolean boolean4 = .Read<System.Boolean>()

		                System.Boolean boolean5 = Stunlock.Sequencer.FlowConditionFunctions.DoComparison()
		            endif
                    

		            if (evaluationMode == constant33)

		                if (boolean5 == False)
		                else

		                    if (evaluationMode == constant35)

		                        if (boolean5 == False)
		                        endif
                                
		                        local4 += 1
		                    endif
                            
		                endif
                        
		                return True
		            endif
                    
		            System.ArgumentException argumentException = new System.ArgumentException()

		            argumentException..ctor()



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.FlowConditionFunctions
	static System.Boolean DoComparison(Stunlock.Sequencer.ConditionType conditionType, System.Int32 a, System.Int32 b)

		if (conditionType <= 5)
		    System.Int32 local3 = conditionType.value__
		    conditionType += constant2
		    System.Boolean local4 = a == b
		    return local4
		    System.Boolean local5 = a != b
		    return local5
		    System.Boolean local6 = a > b
		    return local6
		    System.Boolean local7 = a <= b
		    return local7
		    System.Boolean local8 = a < b
		    return local8
		    System.Boolean local9 = a <= b
		    return local9
		endif
        
		System.ArgumentException argumentException = new System.ArgumentException()

		argumentException..ctor()
		 += constant5
		argumentException += DoComparison



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.FlowConditionFunctions
	static System.Boolean DoComparison(Stunlock.Sequencer.ConditionType conditionType, System.Single a, System.Single b)

		if (conditionType <= 5)
		    System.Int32 local3 = conditionType.value__
		    conditionType += constant2

		    if (conditionType != 5)
		        ulong local4 = 0
		        return local4

		        if (conditionType != 5)
		        endif
                
		        System.Int64 local5 = 1
		        return local5
		        return local5
		        return local5
		        return local5
		        return local5
		    endif
            
		    System.ArgumentException argumentException = new System.ArgumentException()

		    argumentException..ctor()
		     += constant5
		     += DoComparison
		     += argumentException
		     += DoComparison
		    argumentException += DoComparison



	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.FlowConditionFunctions
	static System.Boolean DoComparison(Stunlock.Sequencer.ConditionType conditionType, System.Boolean a, System.Boolean b)

		if (conditionType <= 5)
		    System.Int32 local3 = conditionType.value__
		    conditionType += constant2
		    return a
		    return a

		    if (a == False)
		        ulong local4 = 0
		        return local4
		    endif
            
		    a = b
		    return a
		    a = b
		    return a
		    return a
		    return a
		endif
        
		System.ArgumentException argumentException = new System.ArgumentException()

		argumentException..ctor()


