Type: NativeArrayExtension


	Generated Pseudocode:

	Declaring Type: MagicaCloth.NativeArrayExtension
	static System.Void CopyToFast(Unity.Collections.NativeArray`1<T> nativeArray, System.Int32 startIndex, T2[] array)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.NativeArrayExtension
	static System.Void CopyToFast(Unity.Collections.NativeArray`1<T> nativeArray, System.Int32 startIndex, Unity.Collections.NativeArray`1<T> array)
		System.Int32 m_Length = array.m_Length
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.NativeArrayExtension
	static System.Void CopyBlock(Unity.Collections.NativeArray`1<T> nativeArray, System.Int32 sourceIndex, System.Int32 destinationIndex, System.Int32 count)
		count = destinationIndex
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.NativeArrayExtension
	static System.Void CopyFromFast(Unity.Collections.NativeArray`1<T> nativeArray, Unity.Collections.NativeArray`1<T> array)
		System.Int32 m_Length = array.m_Length
		return



	Generated Pseudocode:

	Declaring Type: MagicaCloth.NativeArrayExtension
	static System.Void CopyFromFast(Unity.Collections.NativeArray`1<T> nativeArray, System.Int32 startIndex, T2[] array)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: MagicaCloth.NativeArrayExtension
	static System.Void SetValue(Unity.Collections.NativeArray`1<T> nativeArray, System.Int32 startIndex, System.Int32 count, T value)

		if (count > 0)
		endif
        
		return


