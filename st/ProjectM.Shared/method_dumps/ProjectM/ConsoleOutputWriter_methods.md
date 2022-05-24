Type: ConsoleOutputWriter


	Generated Pseudocode:

	Declaring Type: ProjectM.ConsoleOutputWriter
	System.Void add_OnWrite(System.Action`1<System.String> value)
		System.Action`1<System.String> onWrite = this.OnWrite

		System.Delegate delegate = System.Delegate.Combine(onWrite, value) //(Delegate a, Delegate b)

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_1813C8063
            endif
		endif
        

		if (delegate == onWrite)
		    return

		    INSN_1813C8063:



	Generated Pseudocode:

	Declaring Type: ProjectM.ConsoleOutputWriter
	System.Void remove_OnWrite(System.Action`1<System.String> value)
		System.Action`1<System.String> onWrite = this.OnWrite

		System.Delegate delegate = System.Delegate.Remove(onWrite, value) //(Delegate source, Delegate value)

		if (delegate != 0)

		    if (delegate == 0)
                goto INSN_1813C8183
            endif
		endif
        

		if (delegate == onWrite)
		    return

		    INSN_1813C8183:



	Generated Pseudocode:

	Declaring Type: ProjectM.ConsoleOutputWriter
	System.Boolean get_CanRead()
		ulong local1 = 0
		return local1



	Generated Pseudocode:

	Declaring Type: ProjectM.ConsoleOutputWriter
	System.Boolean get_CanSeek()
		ulong local1 = 0
		return local1



	Generated Pseudocode:

	Declaring Type: ProjectM.ConsoleOutputWriter
	System.Boolean get_CanWrite()
		return True



	Generated Pseudocode:

	Declaring Type: ProjectM.ConsoleOutputWriter
	System.Void Flush()
		ulong local2 = 0

		.Length = local2

		if (this.OnWrite != 0)

		    [instruction error - managed method being called is null]

		    if (ConsoleOutputWriter == 0)
		        System.Action`1<System.String> onWrite = this.OnWrite

		        onWrite.Invoke()
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ConsoleOutputWriter
	System.Int64 get_Length()
		System.NotImplementedException notImplementedException = new System.NotImplementedException()

		notImplementedException..ctor()



	Generated Pseudocode:

	Declaring Type: ProjectM.ConsoleOutputWriter
	System.Int64 get_Position()
		System.NotImplementedException notImplementedException = new System.NotImplementedException()

		notImplementedException..ctor()



	Generated Pseudocode:

	Declaring Type: ProjectM.ConsoleOutputWriter
	System.Void set_Position(System.Int64 value)
		System.NotImplementedException notImplementedException = new System.NotImplementedException()

		notImplementedException..ctor()



	Generated Pseudocode:

	Declaring Type: ProjectM.ConsoleOutputWriter
	System.Int32 Read(System.Byte[] buffer, System.Int32 offset, System.Int32 count)
		System.NotImplementedException notImplementedException = new System.NotImplementedException()

		notImplementedException..ctor()



	Generated Pseudocode:

	Declaring Type: ProjectM.ConsoleOutputWriter
	System.Int64 Seek(System.Int64 offset, System.IO.SeekOrigin origin)
		System.NotImplementedException notImplementedException = new System.NotImplementedException()

		notImplementedException..ctor()



	Generated Pseudocode:

	Declaring Type: ProjectM.ConsoleOutputWriter
	System.Void SetLength(System.Int64 value)
		System.NotImplementedException notImplementedException = new System.NotImplementedException()

		notImplementedException..ctor()



	Generated Pseudocode:

	Declaring Type: ProjectM.ConsoleOutputWriter
	System.Void Write(System.Byte[] buffer, System.Int32 offset, System.Int32 count)
		ulong local4 = 0

		System.Text.Encoding uTF8 = System.Text.Encoding.UTF8

		System.String string = uTF8.GetString(buffer, offset, count) //(Byte[] bytes, Int32 index, Int32 count)

		[instruction error - managed method being called is null]

		if (string == 0)

		    [instruction error - managed method being called is null]

		    if (string == 0)

		        [instruction error - managed method being called is null]

		        if (string == 0)

		            if (constant18 == 0)
		                System.Text.StringBuilder stringBuilder = new System.Text.StringBuilder()

		                stringBuilder..ctor()
		                stringBuilder. = stringBuilder
		            endif
                    

		            System.Text.StringBuilder stringBuilder2 = .Append(string) //(String value)
		        endif
                
		        return
		        throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ConsoleOutputWriter
	System.Void .ctor()

		base..ctor()
		return


