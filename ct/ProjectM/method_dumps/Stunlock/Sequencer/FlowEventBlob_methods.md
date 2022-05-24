Type: FlowEventBlob


	Generated Pseudocode:

	Declaring Type: Stunlock.Sequencer.FlowEventBlob
	static System.Int32 GetLocalRepeats(Stunlock.Sequencer.FlowEventBlob& flowEventBlog, Stunlock.Sequencer.Blackboard& blackboard)
		Stunlock.Sequencer.PlayModeEnum playMode = flowEventBlog.PlayMode

		if (playMode != constant4)

		    if (playMode != constant4)

		        if (playMode == constant5)
		            System.Int64 local3 = 0x7FFFFFFF
		            return local3
		        endif
                

		        System.Int32 int32 = .Read<System.Int32>()
		        return int32
		    endif
            
		    ulong local5 = 0
		    return local5
		endif
        
		System.NotImplementedException notImplementedException = new System.NotImplementedException()

		notImplementedException..ctor()


