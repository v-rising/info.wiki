Type: SystemGuidWrapper


	Generated Pseudocode:

	Declaring Type: ProjectM.SystemGuidWrapper
	System.Guid get_Guid()
		this._Guid = constant1
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.SystemGuidWrapper
	System.Int32 get_a()
		return constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.SystemGuidWrapper
	System.Int16 get_b()
		System.Int16 int16 = this._b
		return int16



	Generated Pseudocode:

	Declaring Type: ProjectM.SystemGuidWrapper
	System.Int16 get_c()
		System.Int16 int16 = this._c
		return int16



	Generated Pseudocode:

	Declaring Type: ProjectM.SystemGuidWrapper
	System.Byte get_d()
		System.Byte byte = this._d
		return byte



	Generated Pseudocode:

	Declaring Type: ProjectM.SystemGuidWrapper
	System.Byte get_e()
		System.Byte byte = this._e
		return byte



	Generated Pseudocode:

	Declaring Type: ProjectM.SystemGuidWrapper
	System.Byte get_f()
		System.Byte byte = this._f
		return byte



	Generated Pseudocode:

	Declaring Type: ProjectM.SystemGuidWrapper
	System.Byte get_g()
		System.Byte byte = this._g
		return byte



	Generated Pseudocode:

	Declaring Type: ProjectM.SystemGuidWrapper
	System.Byte get_h()
		System.Byte byte = this._h
		return byte



	Generated Pseudocode:

	Declaring Type: ProjectM.SystemGuidWrapper
	System.Byte get_i()
		System.Byte byte = this._i
		return byte



	Generated Pseudocode:

	Declaring Type: ProjectM.SystemGuidWrapper
	System.Byte get_j()
		System.Byte byte = this._j
		return byte



	Generated Pseudocode:

	Declaring Type: ProjectM.SystemGuidWrapper
	System.Byte get_k()
		System.Byte byte = this._k
		return byte



	Generated Pseudocode:

	Declaring Type: ProjectM.SystemGuidWrapper
	System.Void .ctor(System.Guid guid)
		this._Guid = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SystemGuidWrapper
	System.Byte get_Item(System.Int32 index)

		if (index <= 15)
		    index += constant2
		      = this.
		    return index
		      = this.
		    return index
		    return constant3
		    return constant4
		      = this.
		    return constant4
		    System.Int16 int16 = this._b
		    return int16
		      = this.
		    return int16
		    System.Int16 int162 = this._c
		    return int162
		    System.Byte byte = this._d
		    return byte
		    System.Byte byte2 = this._e
		    return byte2
		    System.Byte byte3 = this._f
		    return byte3
		    System.Byte byte4 = this._g
		    return byte4
		    System.Byte byte5 = this._h
		    return byte5
		    System.Byte byte6 = this._i
		    return byte6
		    System.Byte byte7 = this._j
		    return byte7
		    System.Byte byte8 = this._k
		    return byte8
		endif
        

		System.String string = .ToString()

		System.String string2 = System.String.Concat("StunGUID. Byte index out of range ", string) //(String str0, String str1)
		System.IndexOutOfRangeException indexOutOfRangeException = new System.IndexOutOfRangeException()

		indexOutOfRangeException..ctor(string2) //(String message)
		 += 112
		 += get_Item
		 += 112
		 += 86442864
		 += 88802160
		 += 89981808
		 += 880
		 += 3435922288



	Generated Pseudocode:

	Declaring Type: ProjectM.SystemGuidWrapper
	static ProjectM.SystemGuidWrapper FromBytes(System.Byte b1, System.Byte b2, System.Byte b3, System.Byte b4, System.Byte b5, System.Byte b6, System.Byte b7, System.Byte b8, System.Byte b9, System.Byte b10, System.Byte b11, System.Byte b12, System.Byte b13, System.Byte b14, System.Byte b15, System.Byte b16)
		ulong local16 = 0
		b3 = b4

		[instruction error - managed method being called is null]
		b1.m_value = local16
		return b1


