Type: SocketNamesAttribute


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SocketNamesAttribute
	System.Collections.Generic.List`1<System.String> get_SocketNames()
		System.Collections.Generic.List`1<System.String> _SocketNames = this._SocketNames
		return _SocketNames



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SocketNamesAttribute
	System.Void .ctor(System.String[] socketNames)

		base..ctor()
		System.Collections.Generic.List`1<System.String> list = new System.Collections.Generic.List`1<System.String>()

		list..ctor(socketNames) //(IEnumerable`1 collection)
		this._SocketNames = list



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SocketNamesAttribute
	System.String GetSocketName(System.Int32 index)
		System.Collections.Generic.List`1<System.String> _SocketNames = this._SocketNames

		if (_SocketNames != 0)

		    if (index < )
		        ulong local3 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		        T[] _items = _SocketNames._items
		        T t = _items[index]
		        return t
		    endif
            
		    return ""


