# Time

**Tobacco Time**, much like other [tobacco bindings](https://github.com/fedjabosnic/tobacco), provides _static access to system date and time_, without the need to implement proxy/utility classes or directly inject them into your consuming classes - all while making it easy to mock behavior in unit tests.

Time is accessed through Tobacco's static `Environment` container and provides `Local`, `Universal` and `Localized` time. Tobacco also makes it easy to mock the time from within your unit tests, simply set the `Environment.Time` static component to a mock or virtual implementation and off you go.

#### Usage

Reference tobacco via a using statement:
- `using Tobacco;`

Ensure you app binds the required tobacco environment:
- `Environment.Actual()` for the real app
- `Environment.Virtual()` for unit tests

Replace usage of system calls in your code:
- Use `Environment.Time.Local` in place of `DateTime.Now`
- Use `Environment.Time.Universal` in place of `DateTime.UtcNow`

Mock behavior in unit tests (Ninject syntax):
- `Environment.Time = Mock.Of<ITime>();`

#### Bindings

Since tobacco components are statically accessed, binding an implementation will affect all consuming code in the current app domain. You should bind actual implementations in your application's startup/bootstrap code and virtual/mock implementations in your unit tests.

>**Tobacco** is **'safe by default'**, so _by default all components will bind to their **virtual** implementations_. This helps avoid accidental access to real resources in unit tests. You need to remember to bind the actual implementations in you application's bootstrap/startup code...

As with all tobacco components, two implementation of time are provided by default, `Actual` and `Virtual`. You can also implement custom versions or mocks via the interface `Tobacco.ITime`.

To directly bind the actual time implementation:
- `Environment.Time = new Tobacco.Time.Actual();`

To directly bind the virtual time implementation:
- `Environment.Time = new Tobacco.Time.Virtual();`

To directly bind a custom time implementation:
- `Environment.Time = new MyCustomTime();`

You can also bind all tobacco components to default implementations with a single call:
- `Environment.Actual();`
- `Environment.Virtual();`

To bind a mock time implementation:
- `Environment.Time = Mock.Of<ITime>();`

#### Example
An example of usage:

```csharp
using System;
using Tobacco;

namespace MyCoolAppThatUsesTime
{
    class Program
    {
        static void Main(string[] args)
        {
            // Bind actual tobacco components on app startup
            Environment.Actual();

            var checker = new NightChecker();

            Console.WriteLine("Is it night here? " + (checker.IsItNightHere() ? "yes" : "no"));
            Console.WriteLine("Is it night in New York? " + (checker.IsItNightInNewYork() ? "yes" : "no"));

            Console.Read();
        }
    }

    public class NightChecker
    {
        public bool IsItNightHere()
        {
            return IsItNight(Environment.Time.Local);
        }

        public bool IsItNightInNewYork()
        {
            return IsItNight(Environment.Time.Localized("Eastern Standard Time"));
        }

        private bool IsItNight(DateTime datetime)
        {
            return datetime.Hour >= 20 || datetime.Hour < 5 ? true : false;
        }
    }
}
```

An example of unit testing:

```csharp
using System;
using Tobacco;
using FluentAssertions;
using Microsoft.VisualStudio.TestTools.UnitTesting;
using Moq;

namespace MyCoolAppThatUsesTime.Test
{
    [TestClass]
    public class asking_whether_it_is_night_locally
    {
        private Virtual _time = new Virtual();

        [TestInitialize]
        public void Setup()
        {
            Environment.Time = _time;
        }

        [TestMethod]
        public void should_return_true_if_the_local_time_is_2_am()
        {
            // Mock time by setting the time on the virtual component
            _time.Local = DateTime.Parse("21/01/2014 02:38:12");

            var subject = new NightChecker();

            subject.IsItNightHere().Should().Be(true);
        }

        [TestMethod]
        public void should_return_false_if_the_local_time_is_5_pm()
        {
            // Mock time by setting the time on the virtual component
            _time.Local = DateTime.Parse("29/07/2014 17:18:44");

            var subject = new NightChecker();

            subject.IsItNightHere().Should().Be(false);
        }
    }

    [TestClass]
    public class asking_whether_it_is_night_in_new_york
    {
        [TestMethod]
        public void should_return_true_if_the_time_in_new_york_is_4_am()
        {
            // Mock time with an inline Moq mock object
            Environment.Time = Mock.Of<ITime>(t => t.Localized("Eastern Standard Time") == DateTime.Parse("21/01/2014 04:38:12"));

            var subject = new NightChecker();

            subject.IsItNightInNewYork().Should().Be(true);
        }

        [TestMethod]
        public void should_change_from_false_to_true_as_the_time_crosses_8_pm()
        {
            var time = new Mock<ITime>();
            var subject = new NightChecker();

            // Mock time with a Moq mock object
            Environment.Time = time.Object;

            time.Setup(t => t.Localized("Eastern Standard Time")).Returns(DateTime.Parse("21/01/2014 19:59:59"));

            subject.IsItNightInNewYork().Should().Be(false);

            time.Setup(t => t.Localized("Eastern Standard Time")).Returns(DateTime.Parse("21/01/2014 20:00:00"));

            subject.IsItNightInNewYork().Should().Be(true);
        }
    }
}
```