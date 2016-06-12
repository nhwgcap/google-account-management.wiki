Groups will be created manually, but membership can be managed by the application. Each list will have a separate class to manage the membership criteria. Basic manipulation of the members via the API will be done by a common top level abstract class `GroupManager` which will add or remove members from the group based on the current set of members returned by the concrete implementation.

```java
public abstract class GroupManager {
    /**
     * Gets the CAPIDs of all the members who should be in the group (typically based on a CAPWATCH download)
     */
    protected abstract Collection<Integer> getMemberIds();

    public final void update() {
        ...
    }
}
```

The concrete subclasses of `GroupManager` should be registered with the application at startup (may be hard-coded initially).

References:
* [`directory.members.insert`](https://developers.google.com/admin-sdk/directory/v1/reference/members/insert)
* [`directory.members.list`](https://developers.google.com/admin-sdk/directory/v1/reference/members/list)
* [`directory.members.delete`](https://developers.google.com/admin-sdk/directory/v1/reference/members/delete)