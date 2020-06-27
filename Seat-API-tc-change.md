this was pretty good implementation

```javascript
it('Create a seat', () => {
      // First create a bidder since it's required for a seat
      let bidderPayload = {};
      cy.fixture('bidder.json').then((bidder) => {
        bidderPayload = extend(bidderPayload, bidder);
        bidderPayload.name = nameHelper.generateName('API-Bidder_created');
      });

      let seatPayload = {};
      cy.fixture('seat.json').then((seat) => {
        seatPayload = extend(seatPayload, seat);
        seatPayload.name = nameHelper.generateName('API-Seat_created');
        seatPayload.auction_identifier = seatAuctionId;
      });

      const bidderReqOpts = getRequest({
        method: 'POST',
        body: bidderPayload,
        url: '/api/v1/bidder',
      });

      cy.request(bidderReqOpts).then((resp) => {
        seatPayload.bidder_id = resp.body.id;

        assert.equal(resp.status, 200, 'Request header is 200');
        assert.isAbove(resp.body.id, 0, 'Response value');
      });

      const seatReqOpts = getRequest({
        method: 'POST',
        body: seatPayload,
      });

      cy.request(seatReqOpts).then((resp) => {
        seatId = resp.body.id;

        assert.equal(resp.status, 200, 'status value ');
        assert.isAbove(resp.body.id, 0, 'seat id above 0 ');
      });
    });

    it('Retrieve the seat', () => {
      const requestOptions = getRequest();
      requestOptions.url += `/${seatId}`;

      cy.request(requestOptions)
        .then((resp) => {
          assert.equal(resp.status, 200, 'status value ');
          assert.isAbove(resp.body.id, 0, 'seat id above 0 ');
        });
    });```