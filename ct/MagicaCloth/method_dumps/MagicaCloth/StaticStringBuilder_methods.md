Type: StaticStringBuilder


	Generated Pseudocode:

	Declaring Type: MagicaCloth.StaticStringBuilder
	static System.Text.StringBuilder get_Instance()
		  = .
		return constant10



	Generated Pseudocode:

	Declaring Type: MagicaCloth.StaticStringBuilder
	static System.Void Clear()
		  = .
		ulong local1 = 0

		.Length = local1
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.StaticStringBuilder
	static System.Text.StringBuilder Append(System.Object[] args)
		ulong local1 = 0
		System.Int32 length = args.Length

		if (local1 < length)
		    System.Int32 length2 = args.Length
		      = .
		    System.Object object = args[local1]

		    System.Text.StringBuilder stringBuilder = .Append(object) //(Object value)
		    local1 += 1
		endif
        
		  = .
		return constant18
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.StaticStringBuilder
	static System.Text.StringBuilder AppendLine(System.Object[] args)
		ulong local1 = 0
		System.Int32 length = args.Length

		if (local1 < length)
		    System.Int32 length2 = args.Length
		      = .
		    System.Object object = args[local1]

		    System.Text.StringBuilder stringBuilder = .Append(object) //(Object value)
		    local1 += 1
		endif
        
		  = .

		System.Text.StringBuilder stringBuilder2 = .Append("
        ") //(String value)
		  = .
		return constant24
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.StaticStringBuilder
	static System.Text.StringBuilder AppendLine()
		  = .

		System.Text.StringBuilder stringBuilder = .Append("
        ") //(String value)
		  = .
		return constant15
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.StaticStringBuilder
	static System.String AppendToString(System.Object[] args)
		  = .
		ulong local2 = 0

		.Length = local2
		ulong local3 = 0
		System.Int32 length = args.Length

		if (local3 < length)
		    System.Int32 length2 = args.Length
		      = .
		    System.Object object = args[local3]

		    System.Text.StringBuilder stringBuilder = .Append(object) //(Object value)
		    local3 += 1
		endif
        
		  = .
		  = .

		[instruction error - managed method being called is null]
		return constant26
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.StaticStringBuilder
	static System.String ToString()
		  = .
		  = .

		[instruction error - managed method being called is null]
		return constant10
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.StaticStringBuilder
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.StaticStringBuilder
	static System.Void .cctor()
		System.Text.StringBuilder stringBuilder = new System.Text.StringBuilder()

		stringBuilder..ctor(1024) //(Int32 capacity)
		. = stringBuilder


