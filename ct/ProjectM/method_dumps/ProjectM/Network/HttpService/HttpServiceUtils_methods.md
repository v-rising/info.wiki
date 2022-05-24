Type: HttpServiceUtils


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.HttpService.HttpServiceUtils
	static Newtonsoft.Json.Formatting get_SendFormatting()
		  = .
		  = .

		[instruction error - managed method being called is null]
		return constant10
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.HttpService.HttpServiceUtils
	static System.Void set_SendFormatting(Newtonsoft.Json.Formatting value)
		System.Int32 local1 = value.value__
		  = .
		  = .

		[instruction error - managed method being called is null]
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.HttpService.HttpServiceUtils
	static System.Boolean TryReadObject(System.IO.Stream stream, System.Text.Encoding encoding, T& obj, System.Exception& exc)
		ulong local5 = 0
		exc. = local5
		System.IO.StreamReader streamReader = new System.IO.StreamReader()

		streamReader..ctor(stream, encoding) //(Stream stream, Encoding encoding)

		System.String string = streamReader.ReadToEnd()

		if (streamReader != 0)
		endif
        

		if (local5 != 0)
            goto INSN_181E97CF6
        endif

		if (local11 == 0)
            goto INSN_181E97AD2
        endif
		System.UInt32 local13 = local11 - 1

		INSN_181E97AD2:
		System.IO.StringReader stringReader = new System.IO.StringReader()

		stringReader..ctor(string) //(String s)
		Newtonsoft.Json.JsonTextReader jsonTextReader = new Newtonsoft.Json.JsonTextReader()

		jsonTextReader..ctor(stringReader) //(TextReader reader)
		  = .

		System.String string2 = System.String.Concat("Exception when reading object with input: ", string) //(String str0, String str1)
		System.Exception exception = new System.Exception()

		exception..ctor()
		ulong local25 = 0

		System.String string3 = System.String.Concat("Exception when reading object with input: ", string) //(String str0, String str1)
		System.Exception exception2 = new System.Exception()

		exception2..ctor()
		ulong local32 = 0

		if (jsonTextReader == 0)
            goto INSN_181E97CD9
        endif

		INSN_181E97CD9:

		if (local5 != 0)
            goto INSN_181E97D07
        endif
		return local32
		throw new System.NullReferenceException()

		INSN_181E97CF6:
		throw new System.NullReferenceException()

		INSN_181E97D07:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.HttpService.HttpServiceUtils
	static T ReadObject(System.IO.Stream stream, System.String charSet)

		[instruction error - managed method being called is null]

		if (HttpServiceUtils == 0)

		    System.Text.Encoding encoding = System.Text.Encoding.GetEncoding(charSet) //(String name)
		else
		    ulong local5 = 0

		    System.Text.Encoding uTF8 = System.Text.Encoding.UTF8
		endif
        

		System.Boolean canRead = stream.CanRead
		return canRead



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.HttpService.HttpServiceUtils
	static T ReadObject(System.IO.Stream stream, System.Text.Encoding encoding)
		ulong local2 = 0

		if (local2 != 0)
		    return local2
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.HttpService.HttpServiceUtils
	static T ReadObject(System.Net.HttpListenerContext context)
		ulong local2 = 0
		System.Net.HttpListenerRequest request = context.request

		System.IO.Stream inputStream = request.InputStream
		System.Net.HttpListenerRequest request2 = context.request

		System.Text.Encoding contentEncoding = request2.ContentEncoding
		ulong local9 = 0

		System.Text.Encoding default = System.Text.Encoding.Default

		if (contentEncoding != default)
		    System.Net.HttpListenerRequest request3 = context.request

		    System.Text.Encoding contentEncoding2 = request3.ContentEncoding
		else
		    ulong local14 = 0

		    System.Text.Encoding uTF8 = System.Text.Encoding.UTF8
		endif
        

		if (inputStream == 0)
            goto INSN_181E97625
        endif

		INSN_181E97625:

		if (constant15 != 0)
            goto INSN_181E9764B
        endif
		return uTF8
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_181E9764B:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.HttpService.HttpServiceUtils
	static System.Void SerializeObject(System.IO.Stream stream, T obj)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0

		System.Text.Encoding uTF8 = System.Text.Encoding.UTF8
		System.IO.StreamWriter streamWriter = new System.IO.StreamWriter()

		streamWriter..ctor(stream, uTF8) //(Stream stream, Encoding encoding)
		Newtonsoft.Json.JsonTextWriter jsonTextWriter = new Newtonsoft.Json.JsonTextWriter()

		jsonTextWriter..ctor(streamWriter) //(TextWriter textWriter)
		  = .
		  = .

		jsonTextWriter.set_Formatting()
		  = .
		  = uTF8.

		System.Type typeFromHandle = System.Type.GetTypeFromHandle()

		uTF8.Serialize()

		if (jsonTextWriter != 0)
		endif
        

		if (constant27 != 0)
            goto INSN_181E97969
        endif

		if (local13 == 0)
            goto INSN_181E97914
        endif
		System.UInt32 local15 = local13 - 1

		if ( != 84)
            goto INSN_181E97914
        endif

		INSN_181E97914:

		if (streamWriter == 0)
            goto INSN_181E97939
        endif

		INSN_181E97939:

		if (constant33 != 0)
            goto INSN_181E97974
        endif
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_181E97969:

		INSN_181E97974:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.HttpService.HttpServiceUtils
	static System.Void ObjectResponse(System.Net.HttpListenerContext context, T obj)
		ulong local3 = 0
		System.Net.HttpListenerResponse response = context.response

		response.ContentType = "application/json; charset=UTF-8"
		System.Net.HttpListenerResponse response2 = context.response

		System.IO.Stream outputStream = response2.OutputStream

		if (outputStream != 0)
		endif
        

		if (constant15 != 0)
            goto INSN_181E9744D
        endif
		return

		INSN_181E9744D:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.HttpService.HttpServiceUtils
	static System.Void .cctor()
		ulong local0 = 0

		Newtonsoft.Json.JsonSerializer jsonSerializer = Newtonsoft.Json.JsonSerializer.CreateDefault()
		. = jsonSerializer


