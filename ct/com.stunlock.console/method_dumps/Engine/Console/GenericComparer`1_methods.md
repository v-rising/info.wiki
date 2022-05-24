Type: GenericComparer`1


	Generated Pseudocode:

	Declaring Type: Engine.Console.GenericComparer`1
	System.Void .ctor(System.Comparison`1<T> comparison)

		base.FlushToDisk()
		this._Comparison = comparison
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: Engine.Console.GenericComparer`1
	System.Int32 Compare(T x, T y)
		System.Comparison`1<T> _Comparison = this._Comparison

		System.Object object = _Comparison.Clone()
		return object
		throw new System.NullReferenceException()


