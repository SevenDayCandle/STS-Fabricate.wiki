Any object (e.g. card, relic) that relies on PSkills to determine its effects needs to implement the PointerProvider interface. This interface allows skills to refer back to their owner to update their values, and also provides some convenient methods to manage an object's skills. All PointerProviders need to implement the following methods:
- Skills getSkills(): the Skills object that contains all of the owner's PSkills
- String getName(): a user-facing moniker for the object
- String getID(): a system-facing identifier for the object