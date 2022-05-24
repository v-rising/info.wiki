Type: ReadWriteQueue`1


	Generated Pseudocode:

	Declaring Type: VivoxUnity.Common.ReadWriteQueue`1
	System.Void Clear()
		System.Collections.Generic.List`1<T> _items = this._items

		System.Collections.Generic.IEnumerator`1<T> enumerator = _items.GetEnumerator()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Common.ReadWriteQueue`1
	System.Void Enqueue(T item)
		System.Collections.Generic.List`1<T> _items = this._items

		_items.Add(item) //(T )
		System.EventHandler`1<VivoxUnity.QueueItemAddedEventArgs`1<T>> afterItemAdded = this.AfterItemAdded

		if (afterItemAdded != 0)
		    VivoxUnity.QueueItemAddedEventArgs`1<T> queueItemAddedEventArgs = new VivoxUnity.QueueItemAddedEventArgs`1<T>()

		    queueItemAddedEventArgs..ctor(item) //(T )

		    afterItemAdded.Invoke(this, queueItemAddedEventArgs) //(Object , TEventArgs )
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: VivoxUnity.Common.ReadWriteQueue`1
	System.Void .ctor()
		System.Collections.Generic.List`1<T> list = new System.Collections.Generic.List`1<T>()

		list..ctor()
		this._items = list

		base..ctor()
		return


