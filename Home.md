examples for the ShouldlyExtension.Aggregates library:
<pre>
public class Person
{
    public string Name { get; set; }
    public int Age { get; set; }
}

public void TestMethod()
{
    // Example 1: Testing the last item in a list

    var people = new List<Person>
    {
        new Person { Name = "Alice", Age = 25 },
        new Person { Name = "Bob", Age = 30 },
        new Person { Name = "Charlie", Age = 35 }
    };

    // Assert that the last item in the list is equivalent to a given object
    people.ShouldBeEquivalentToLastItem(new Person { Name = "Charlie", Age = 35 });

    // Assert that the last item in the list, after being sorted by age, is equivalent to a given object
    people.ShouldBeEquivalentToLastItem(x => x.Age, new Person { Name = "Charlie", Age = 35 }, OrderType.Descending);

    // Example 2: Testing the first item in a list

    // Assert that the first item in the list is equivalent to a given object
    people.ShouldBeEquivalentToFirstItem(new Person { Name = "Alice", Age = 25 });

    // Assert that the first item in the list, after being sorted by name, is equivalent to a given object
    people.ShouldBeEquivalentToFirstItem(x => x.Name, new Person { Name = "Alice", Age = 25 }, OrderType.Ascending);

    // Example 3: Testing an empty list

    var emptyList = new List<Person>();

    // Assert that calling ShouldBeEquivalentToLastItem on an empty list raises a NullReferenceException
    Should.Throw<NullReferenceException>(() => emptyList.ShouldBeEquivalentToLastItem(new Person { Name = "Charlie", Age = 35 }));

    // Assert that calling ShouldBeEquivalentToLastItem with sorting on an empty list raises a NullReferenceException
    Should.Throw<NullReferenceException>(() => emptyList.ShouldBeEquivalentToLastItem(x => x.Age, new Person { Name = "Charlie", Age = 35 }, OrderType.Ascending));

    // Assert that calling ShouldBeEquivalentToFirstItem on an empty list raises a NullReferenceException
    Should.Throw<NullReferenceException>(() => emptyList.ShouldBeEquivalentToFirstItem(new Person { Name = "Alice", Age = 25 }));

    // Assert that calling ShouldBeEquivalentToFirstItem with sorting on an empty list raises a NullReferenceException
    Should.Throw<NullReferenceException>(() => emptyList.ShouldBeEquivalentToFirstItem(x => x.Name, new Person { Name = "Alice", Age = 25 }, OrderType.Ascending));
}
</pre>