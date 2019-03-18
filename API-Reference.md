# Methods
## Rodux.createReducer<State, keyof State, ActionType>
```ts
function createReducer<State, K extends keyof State, ActionType extends Action>(
	value: ValueType,
	actionHandlers: { 
		[name: string]: (state: State, action: ActionType ) => ValueType | State
	},
): Reducer<ValueType, ActionType>;
```

Where `State` is the type of `State` in Rodux.Store. `keyof State` is the name of the value in `State` this reducer affects, and `ActionType` is an `Action<Type>`.

Example usage:
```ts
interface SetCharactersAction extends Rodux.Action<"setCharacters"> {
	characters: Array<ClientCharacter>;
}

const charactersAddedReducer = Rodux.createReducer<ICharacterSelectionStoreState, "characters", SetCharactersAction>(
	[],
	{
		setCharacters: (state, action) => {
			return action.characters;
		},
	},
);
```


## Rodux.combineReducers<State, ActionTypes>
```ts
function combineReducers<State, ActionTypes>(
	reducers: { [name: keyof State]: Reducer<ValueType, ActionTypes> },
): Reducer<State, ActionTypes>;
```

Example:
```ts
interface CharacterSelectedAction extends Rodux.Action<"selectCharacter"> {
	selected: ClientCharacter;
}

interface SetCharactersAction extends Rodux.Action<"setCharacters"> {
	characters: Array<ClientCharacter>;
}

const selectedReducer = Rodux.createReducer<ICharacterSelectionStoreState, "selected", CharacterSelectedAction>(
	undefined,
	{
		selectRandomCharacter: (state, action) => {
			if (state) {
				return Table.random(state.characters);
			}
		},
		selectCharacter: (state, action) => {
			return action.selected;
		},
	},
);

const charactersAddedReducer = Rodux.createReducer<ICharacterSelectionStoreState, "characters", SetCharactersAction>(
	[],
	{
		setCharacters: (state, action) => {
			return action.characters;
		},
	},
);

const reducers = Rodux.combineReducers<ICharacterSelectionStoreState, SetCharactersAction | CharacterSelectedAction>({
	selected: selectedReducer,
	characters: charactersAddedReducer,
});
```


# Class
## class Rodux.Store
The main interface of Rodux.

```ts
class Rodux.Store<S> {
	dispatch<T extends Action>(action: T): T;
	getState(): S;
	changed: StoreChangedSignal<S>;
	destruct(): void;
	flush(): void;
}
```