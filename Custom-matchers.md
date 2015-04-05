To implement the custom assertion, you should `use ESpec.Assertions.Interface` and implement three functions
`match/2`, `success_message/4`, and `error_message/4`.
The `match` function receives `subject` and `data` and should return the term `{true, result}` or `{false, result}`.
`success_message` and `error_message` receive `subject`, `data`, `result`, and `positive` value and must return the string with informative message.
Let's look at the example of assertion which check if the subject in a divisor of some number:
```elixir
defmodule BeDivisorOfAssertion do
  use ESpec.Assertions.Interface

  defp match(subject, number) do
    result = rem(number, subject)
    {result == 0, , result}
  end

  defp success_message(subject, number, _result, positive) do
    to = if positive, do: "is", else: "is not"
    "`#{inspect subject}` #{to} the divisor of #{number}."
  end  

  defp error_message(subject, number, result, positive) do
    to = if positive, do: "to", else: "not to"
    "Expected `#{inspect subject}` #{to} be the divisor of `#{number}`, but the remainder is '#{result}'."
  end
end
```
To use the assertion you need to register the assertion and define helper function and make it available in you spec. There is `ESpec.register_assertions/1` which register ESpec assertions. It accepts a list of `{:key, Module}` pairs. Let's continue the example:
```elixir
defmodule MyCustomAssertions do

  defmacro __using__(_arg) do
    quote do
      def be_divisor_of(number), do: {:be_divisor_of, number}
    end
  end	

  ESpec.register_assertions([be_divisor_of: BeDivisorOfAssertion])
end
```
So we registered the new assertion and create the helper `be_divisor_of` the helper should return `{:key, data}`. `:key` will be used to find registered assertion, and data will be send to it.
So, now you can use the custom assertion inside your specs:
```elixir
defmodule CustomAssertionSpec do
  use ESpec
  use CustomAssertions

  subject 3
  it do: should be_divisor_of(6)
  it do: should_not be_divisor_of(5)
end
```
The `positive` value in `success_message` and `error_message` is `true` if you use `to` or `should` and equals `false` when you use `to_not` (`not_to`) or `should_not`.






