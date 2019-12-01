≈In Akka Streams the "steps" of the processing pipeline (the Graph), are referred to as _stages_.
The term _operator_ is used for the fluent DSL's API, such as map, filter, etc.
But in general the term "Stage" is more generic and also could refer to the various fan-in and fan-out shapes.

***
Akka Stream's main shapes we will be dealing with are:

* [Source](Akka-Streams-Source) - has exactly 1 output
* [Flow](Akka-Streams-Flow) - has exactly 1 input and 1 output
* [Sink](Akka-Streams-Sink) - has exactly 1 input


<!-- code -->
```scala
import akka.NotUsed
import akka.actor._
import akka.stream.ActorMaterializer
import akka.stream.scaladsl.{Flow, Sink, Source}

import scala.concurrent.Future

/**
Canonical Akka Streams Example
 **/
object AkkaStreamsLecture {

  implicit val system: ActorSystem = ActorSystem()
  implicit val mat: ActorMaterializer= ActorMaterializer()

  val eventuallyResult: Future[Int] =
    Source(1 to 10)
      .map(_ * 2)
      .runFold(zero = 0)(_ + _)

  val eventuallyResultLessSugar: Future[Int] =
    Source(1 to 10)
      .map(_ * 2)
      .runWith {Sink.fold(zero = 0) { (acc: Int, x: Int) => acc + x }}


  /* now lets do the same but extract the "doubling" function out into a reusable
     flow
   */

  val numbersSource: Source[Int, NotUsed] = Source(iterable = 1 to 10)
  val doublingFlow: Flow[Int, Int, NotUsed] = Flow.fromFunction(((x:Int) => x * 2))
  val sumSink: Sink[Int, Future[Int]] = Sink.fold(zero = 0)((acc:Int, x:Int) => acc + x)

  val eventuallyResultWithFlow: Future[Int] = numbersSource.via(doublingFlow).runWith(sumSink)
}
```
